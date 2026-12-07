# How LLMs work under the hood — What to say on each slide

A full script for the talk, written to be spoken. It runs about 9 minutes 20 seconds at a normal speaking pace, which leaves some room inside 10 minutes. If you speak slowly, use the cuts at the end.

- **[→]** means go to the next page of the PDF.
- The code slides have one page per step: the first page shows the whole code, and each **[→ step N]** page highlights the next part. Say that step's text after you move to its page.
- Times are per slide; the running total is in brackets.
- You don't need to memorize it word for word. Read it a few times and keep the key sentences.

---

## 1. How LLMs work under the hood

*0:15 · [0:15]*

> Hi everyone. Today I'll talk about how large language models work under the hood.
>
> I'll go through six concepts, and for four of them I wrote a small Java program, so you'll see some code too.

**[→]**

---

## 2. What happens between the prompt and the answer?

*0:20 · [0:35]*

> The question behind this talk is: what happens between the moment I send a prompt and the moment the answer comes back?
>
> These are the six concepts. The Java experiments run locally, with no API key. Attention, parameters and training are intuition only.

**[→]**

---

## 3. Models read tokens, not words

*0:30 · [1:05]*

> Let's start with tokens. The model never sees words. The text is cut into tokens: a token can be a whole word, part of a word, or a punctuation mark.
>
> In English, each word here is one token. In Portuguese, "serviço" and "pagamento" are split into pieces.
>
> This matters because everything is measured in tokens: the price, the rate limits, and the context window, which is the maximum number of tokens the model can read at once.

**[→]**

---

## 4. Who decides what a token is?

*0:40 · [1:45]*

> So who decides what a token is? Each model has a tokenizer, built before training.
>
> It starts with single letters. Then it looks at a huge amount of text, finds the pair that appears most often, and merges it into a new token. Here "l" and "o" become "lo", then "lo" and "w" become "low". It repeats this thousands of times until the vocabulary is big enough. Llama 3.2 ended up with about 128,000 tokens.
>
> The result: frequent words become one token, and rare words stay in pieces. And because the text is mostly English, Portuguese gets split more.

**[→]**

---

## 5. Same meaning, different bill

*0:30 · [2:15]*

> In my first experiment I measured this with Llama 3.2 running locally.
>
> The same sentence costs 14 tokens in English and 24 in Portuguese: 71% more, for the same meaning.
>
> JSON is the most expensive: only 2.2 characters per token, because every quote, brace and key becomes a token.
>
> So the language and the format you send to a model are a cost decision.

**[→]**

---

## 6. Code walkthrough: counting tokens

*0:45 · [3:00]*

> Here's how the program counts tokens.

**[→ step 1]**

> It's one method: a text goes in, a number comes out.

**[→ step 2]**

> I build the request with two tricks. `raw: true` sends the text without the chat template, which would add extra tokens. And `num_predict: 1` makes the model stop right away, because I only want it to read.

**[→ step 3]**

> Then it's a normal HTTP POST to Ollama on localhost, with Java's built-in HttpClient. No SDK.

**[→ step 4]**

> The answer has a field called `prompt_eval_count`: exactly how many tokens the model read.

**[→]**

---

## 7. Meaning becomes a direction

*0:45 · [3:45]*

> The second concept is embeddings. An embedding model turns a text into a list of numbers, a vector.
>
> Sentences with similar meaning point in a similar direction. "The server is down" and "The API is not responding" share no important word, but they point almost the same way. The bakery sentence points somewhere else.
>
> Nobody programmed that. The model was trained on huge numbers of sentence pairs that mean the same thing, until similar sentences got similar numbers.
>
> The main use today is RAG: you search your own documents by meaning and put the best matches in the prompt, so the model answers from your data.

**[→]**

---

## 8. Code walkthrough: embeddings

*0:45 · [4:30]*

**[→ step 1]**

> The embedding model runs inside the JVM, as a Maven dependency through LangChain4j.

**[→ step 2]**

> For each sentence, `embed` returns 384 numbers.

**[→ step 3]**

> Then I compare every pair of sentences.

**[→ step 4]**

> This is cosine similarity, written by hand. First, multiply the two vectors position by position and add it all up.

**[→ step 5]**

> Then divide by their lengths, so only the direction matters. Close to 1 means the same meaning; close to 0 means unrelated.
>
> Notice that the comparison is just math. All the understanding is in how the model produced the numbers.

**[→]**

---

## 9. Each token looks back at the others

*0:30 · [5:00]*

> The third concept is attention, intuition only.
>
> In "The server crashed because it ran out of memory", when the model reads "it", it gives a weight to every earlier token. "server" gets most of the attention, so the model knows what "it" means.
>
> It only looks back, never ahead. And a transformer does this over thousands of tokens, in many layers.

**[→]**

---

## 10. One token at a time, by probability

*0:30 · [5:30]*

> The fourth concept is the core one. The model doesn't write a whole answer. It predicts one token.
>
> Given "The payment service is", it gives a probability to every possible next token, and "down" is the most likely.
>
> We pick one, append it, and run the model again, until a stop token. How random that pick is depends on the temperature. First, let's see this loop in code.

**[→]**

---

## 11. Code walkthrough: the bigram model

*0:55 · [6:25]*

> This is the smallest possible language model: a bigram model. It predicts the next character using only the current one.

**[→ step 1]**

> Training reads the text in pairs: the current character and the next one.

**[→ step 2]**

> And training is just counting, in a map of maps. Trained on a README file, it learned that after "q" comes "u" 89% of the time.

**[→ step 3]**

> To pick the next character, each count is raised to the power of one divided by the temperature. I'll explain that on the next slide.

**[→ step 4]**

> Then a weighted random pick: characters with bigger weights win more often. Repeat this 300 times and you get text.
>
> A real LLM replaces the counting table with a neural network, but the loop is the same.

**[→]**

---

## 12. How random is the next pick?

*0:40 · [7:05]*

> So what is temperature? It's a number that controls how random the next pick is. Before picking, it reshapes the probabilities.
>
> With a low temperature, the favorite almost always wins, and my bigram gets stuck repeating "the the the".
>
> At 1, picks follow the odds the model learned, and we get word-like chunks.
>
> With a high temperature, the bars get flat and rare options get a real chance. It becomes noise.
>
> So: low temperature for exact tasks like JSON or extraction, higher for creative tasks.

**[→]**

---

## 13. Code walkthrough: a real LLM

*0:30 · [7:35]*

> Here's the same idea with a real model, Llama 3.2.

**[→ step 1]**

> One prompt with many good answers: suggest a name for a log parsing library.

**[→ step 2]**

> I send it five times at temperature 0 and five times at 1. At 0 the answers repeat; at 1 they change.

**[→ step 3]**

> And temperature is just one field in the request.

**[→]**

---

## 14. What does "3 billion parameters" mean?

*0:50 · [8:25]*

> You often hear that a model has 3 billion or 70 billion parameters. What does that mean?
>
> A parameter is a number the model learned in training. The model is basically these numbers.
>
> In my bigram, the parameters are the counts: about 900. The embedding model has 22 million. Llama 3.2 has 3 billion, and the biggest open models have hundreds of billions. Notice that this is a log scale.
>
> More parameters can store more patterns, so the model can do more, but it needs more memory and costs more to run.
>
> That's why the Llama download was about 2 gigabytes: 3 billion numbers, each compressed to about half a byte.

**[→]**

---

## 15. From text predictor to assistant

*0:35 · [9:00]*

> Training means adjusting those parameters, a tiny bit at a time, so the model makes fewer mistakes. It happens in three stages.
>
> Pre-training: the next-token game on a huge amount of text. That's most of the cost, and the result only completes text.
>
> Instruction tuning: examples of questions and good answers, so it learns to answer.
>
> Human feedback: people rate answers and the model learns what they prefer.
>
> All of this happens once, at the lab. What we do is inference: we use the finished model.

**[→]**

---

## 16. What changes in my day-to-day

*0:20 · [9:20]*

> To finish: cost is tokens. Meaning is vectors. Output is sampling. And knowledge is parameters.
>
> If you want to go further, the next step is calling the model from code, with structured output and tool use.
>
> Thank you! Any questions?

---

## If you're running late

- Slide 4 (tokenizer): skip the last paragraph.
- Slide 9 (attention): skip the last paragraph.
- Slide 15 (training): name the three stages and skip the details.

These save about 35 seconds.
