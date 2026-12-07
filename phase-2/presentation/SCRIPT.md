# How LLMs work under the hood — What to say on each slide

A full script for the talk, written to be spoken. It runs about 10 minutes at a normal speaking pace (around 1,400 words). If you speak slowly, use the cuts at the end.

- **[→]** means press the right arrow. On the code slides it highlights the next step, so say that step's part after you press.
- Times are per slide; the running total is in brackets.
- You don't need to memorize it word for word. Read it a few times and keep the key sentences.

---

## 1. How LLMs work under the hood

*0:15 · [0:15]*

> Hi everyone. Today I'll talk about how large language models work under the hood.
>
> I'll cover six concepts. For four of them I wrote a small Java program, so after each idea I'll show you the code.

**[→]**

---

## 2. Why does the model answer, fail and cost what it does?

*0:25 · [0:40]*

> This talk is about one question: why does the model answer, fail and cost what it does?
>
> These are the six concepts: tokens, embeddings, attention, next-token prediction, training and limitations.
>
> Four of them have an experiment in plain Java 21, with a local model and no API key. Attention and training are intuition only.

**[→]**

---

## 3. Models read tokens, not words

*0:35 · [1:15]*

> Let's start with tokens. The model never sees words. The text is cut into tokens: a token can be a whole word, part of a word, or a punctuation mark.
>
> Look at the Portuguese sentence: "serviço" and "pagamento" are split into pieces. Tokenizers are trained mostly on English text, so other languages usually need more tokens.
>
> And this matters because everything is measured in tokens: the price, the rate limits, and the context window.

**[→]**

---

## 4. Same meaning, different bill

*0:35 · [1:50]*

> In my first experiment I measured this with llama 3.2 running locally.
>
> The same sentence costs 14 tokens in English and 24 in Portuguese. That's 71% more, for exactly the same meaning.
>
> JSON is the most expensive: only 2.2 characters per token, because every quote, brace and key becomes a token.
>
> So the language and the format you send to a model are a cost decision.

**[→]**

---

## 5. Code walkthrough: counting tokens

*1:05 · [2:55]*

> Let's see how the program counts tokens.

**[→ step 1]**

> It's one method: a text goes in, and a number comes out.

**[→ step 2]**

> First I build the request. There are two tricks here. `raw: true` sends the text as it is, without the chat template, because the template would add extra tokens. And `num_predict: 1` tells the model to generate only one token, because I only care about reading the input.

**[→ step 3]**

> Then it's a normal HTTP POST to Ollama on localhost, using Java's built-in HttpClient. No SDK, no library.

**[→ step 4]**

> Ollama's answer has a field called `prompt_eval_count`. That's exactly the number of tokens the model read. I extract it with a regex, and that's the result.
>
> The main method just calls this for five sample texts and divides the characters by the tokens.

**[→]**

---

## 6. Meaning becomes a direction

*0:35 · [3:30]*

> The second concept is embeddings. An embedding model turns a text into a vector, a list of numbers.
>
> The important property is this: sentences with similar meaning point in a similar direction. "The server is down" and "The API is not responding" don't share any important word, but they point almost the same way. A sentence about a bakery points somewhere else.
>
> We measure that angle with cosine similarity. This is the base of semantic search and RAG.

**[→]**

---

## 7. Code walkthrough: embeddings

*1:00 · [4:30]*

**[→ step 1]**

> The embedding model runs inside the JVM. It's a Maven dependency, through LangChain4j. No server and no API key.

**[→ step 2]**

> For each of my ten sentences, `embed` returns a float array with 384 numbers.

**[→ step 3]**

> Then I compare every sentence with every other sentence and keep the best match.

**[→ step 4]**

> And here is cosine similarity, written by hand. First the dot product: multiply the two vectors position by position and add everything up. The result is big when both vectors point the same way.

**[→ step 5]**

> Then I divide by the lengths of the two vectors, so only the angle matters, not the size. That's it: about eight lines of code.
>
> What we expect: the outage sentences find each other, "deploy on Friday" matches "release at the end of the week", and outage versus bakery is close to zero.

**[→]**

---

## 8. Each token looks back at the others

*0:35 · [5:05]*

> The third concept, attention, is intuition only.
>
> In the sentence "The server crashed because it ran out of memory", when the model processes the word "it", it gives a weight to every earlier token. Here "server" gets most of the attention, so the model knows what "it" means.
>
> Two things to notice: it only looks back, never ahead. And compare it with the bigram model I'll show next: the bigram looks at one character back. A transformer looks at thousands of tokens, through many layers.

**[→]**

---

## 9. One token at a time, by probability

*0:30 · [5:35]*

> The fourth concept is the most important one. The model doesn't write a whole answer. It predicts one token.
>
> Given "The payment service is", it gives a probability to every possible next token. "down" is the most likely.
>
> We pick one, append it to the text, and run the model again. Sample, append, repeat, until a stop token. A long answer is just this loop, many times.

**[→]**

---

## 10. Code walkthrough: the bigram model

*1:15 · [6:50]*

> To see this loop without any magic, I built the smallest possible language model: a bigram model. It predicts the next character using only the current one.

**[→ step 1]**

> Training reads the text two characters at a time: the current one and the next one.

**[→ step 2]**

> And training is just counting, in a map of maps: how many times each character follows another. That's the whole model. Trained on a README file, it learned that after "q" comes "u" 89% of the time.

**[→ step 3]**

> To generate text, we sample from those counts. Temperature is just one line: each count is raised to the power of one divided by the temperature.

**[→ step 4]**

> Then a weighted random pick: I roll a random number up to the total and subtract the weights until it runs out. The character where it stops is the next one. The program repeats this 300 times to generate text.
>
> A real LLM replaces this counting table with a neural network, but the generation loop is the same idea.

**[→]**

---

## 11. Temperature reshapes the odds

*0:40 · [7:30]*

> Let me show what temperature does. *(Drag the slider to the left.)* With a low temperature, the most likely option takes almost everything. *(Drag it to the right.)* With a high temperature, the bars get flatter and rare options get a real chance.
>
> On the right is real output from my bigram model. At 0.2 it gets stuck: "the the the". At 1.0 it makes word-like chunks. At 2.0 it's just noise.
>
> There is another setting called top-p: it only samples from the most likely tokens and cuts the long tail.

**[→]**

---

## 12. Code walkthrough: a real LLM

*1:00 · [8:30]*

> The last experiment does the same thing with a real model, llama 3.2 in Ollama.

**[→ step 1]**

> One prompt with many good answers: suggest a name for a Java library that parses log files.

**[→ step 2]**

> I send the same prompt five times at temperature 0, and five times at temperature 1. At 0 the answers should repeat. At 1 they should change.

**[→ step 3]**

> And temperature is just one field in the request JSON. It's the same HTTP call as the first experiment.

**[→ step 4]**

> The second part tests hallucination. I ask about three things that don't exist: a Java method, a Spring Boot version and a research paper. The question is: does the model say it doesn't know, or does it invent an answer? Small models often answer with full confidence.
>
> My rule of thumb: low temperature for JSON, extraction and classification; higher temperature for names and ideas.

**[→]**

---

## 13. From text predictor to assistant

*0:30 · [9:00]*

> The fifth concept is training, in three stages.
>
> Pre-training: the same next-token game, on a huge amount of internet text. The result just continues documents.
>
> Instruction tuning: training on examples of requests and good answers, so it learns to follow instructions.
>
> Alignment, with RLHF and Constitutional AI, makes it helpful and safe.
>
> All of this happens once, at the lab, and it's very expensive. What we do as engineers is inference: we use the finished model.

**[→]**

---

## 14. Plausible text, not true text

*0:35 · [9:35]*

> The last concept is limitations, and they all come from the same fact: the model only continues the text it receives.
>
> No memory: every call starts from zero. A chat app sends the whole conversation again every time, and you pay for those tokens.
>
> Hallucination: it predicts what sounds right, not what is right. That's what the experiment with the fake Java method tests.
>
> Knowledge cutoff: the model is frozen when training ends. Anything new has to come through the prompt, tools or RAG.

**[→]**

---

## 15. What changes in my day-to-day

*0:20 · [9:55]*

> To finish, four things changed how I use these tools.
>
> Cost is tokens. Meaning is vectors. Output is sampling. And plausible is not true.
>
> If you want to go further, the next step is calling the model from code: through the API, with structured output and tool use.
>
> Thank you! Any questions?

---

## If you're running late

- Slide 8 (attention): say only the first paragraph.
- Slide 13 (training): name the three stages and skip the details.
- Slide 11: skip the top-p sentence.

These save about 40 seconds.
