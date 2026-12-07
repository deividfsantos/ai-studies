# Como os LLMs funcionam por dentro — O que falar em cada slide

Tradução de `SCRIPT.md`. Os slides estão em inglês, então as frases de exemplo que aparecem na tela continuam em inglês.

Roteiro completo da apresentação, escrito para ser falado. Leva cerca de 9 minutos e 20 segundos num ritmo normal de fala, o que deixa uma folga dentro dos 10 minutos. Se você fala devagar, use os cortes do final.

- **[→]** significa ir para a próxima página do PDF.
- Os slides de código têm uma página por passo: a primeira página mostra o código inteiro, e cada página **[→ passo N]** destaca a parte seguinte. Fale o texto do passo depois de ir para a página dele.
- Os tempos são por slide; o total acumulado está entre colchetes.
- Você não precisa decorar palavra por palavra. Leia algumas vezes e guarde as frases principais.

---

## 1. Como os LLMs funcionam por dentro

*0:15 · [0:15]*

> Oi, pessoal. Hoje eu vou falar sobre como os grandes modelos de linguagem funcionam por dentro.
>
> Vou passar por seis conceitos, e para quatro deles eu escrevi um pequeno programa em Java, então vocês também vão ver um pouco de código.

**[→]**

---

## 2. O que acontece entre o prompt e a resposta?

*0:20 · [0:35]*

> A pergunta por trás desta apresentação é: o que acontece entre o momento em que eu mando um prompt e o momento em que a resposta volta?
>
> Estes são os seis conceitos. Os experimentos em Java rodam localmente, sem API key. Atenção, parâmetros e treinamento são só intuição.

**[→]**

---

## 3. Modelos leem tokens, não palavras

*0:30 · [1:05]*

> Vamos começar pelos tokens. O modelo nunca vê palavras. O texto é cortado em tokens: um token pode ser uma palavra inteira, um pedaço de palavra ou um sinal de pontuação.
>
> Em inglês, cada palavra aqui é um token. Em português, "serviço" e "pagamento" são divididas em pedaços.
>
> Isso importa porque tudo é medido em tokens: o preço, os limites de uso e a janela de contexto, que é o número máximo de tokens que o modelo consegue ler de uma vez.

**[→]**

---

## 4. Quem decide o que é um token?

*0:40 · [1:45]*

> Então quem decide o que é um token? Cada modelo tem um tokenizer, criado antes do treinamento.
>
> Ele começa com letras soltas. Depois olha uma quantidade enorme de texto, encontra o par que aparece mais vezes e junta esse par num token novo. Aqui "l" e "o" viram "lo", depois "lo" e "w" viram "low". Ele repete isso milhares de vezes até o vocabulário ficar grande o suficiente. O Llama 3.2 terminou com cerca de 128 mil tokens.
>
> O resultado: palavras frequentes viram um token só, e palavras raras ficam em pedaços. E como o texto é principalmente em inglês, o português é mais dividido.

**[→]**

---

## 5. Mesmo significado, conta diferente

*0:30 · [2:15]*

> No meu primeiro experimento eu medi isso com o Llama 3.2 rodando localmente.
>
> A mesma frase custa 14 tokens em inglês e 24 em português: 71% a mais, para o mesmo significado.
>
> JSON é o mais caro: só 2,2 caracteres por token, porque cada aspas, chave e nome de campo vira um token.
>
> Então o idioma e o formato que você manda para um modelo são uma decisão de custo.

**[→]**

---

## 6. Explicando o código: contando tokens

*0:45 · [3:00]*

> Vejam como o programa conta tokens.

**[→ passo 1]**

> É um método só: entra um texto e sai um número.

**[→ passo 2]**

> Eu monto a requisição com dois truques. `raw: true` manda o texto sem o template de chat, que adicionaria tokens extras. E `num_predict: 1` faz o modelo parar na hora, porque eu só quero que ele leia.

**[→ passo 3]**

> Depois é um POST HTTP normal para o Ollama no localhost, com o HttpClient que já vem no Java. Sem SDK.

**[→ passo 4]**

> A resposta tem um campo chamado `prompt_eval_count`: exatamente quantos tokens o modelo leu.

**[→]**

---

## 7. O significado vira uma direção

*0:45 · [3:45]*

> O segundo conceito são os embeddings. Um modelo de embeddings transforma um texto numa lista de números, um vetor.
>
> Frases com significado parecido apontam numa direção parecida. "The server is down" e "The API is not responding" não têm nenhuma palavra importante em comum, mas apontam quase para o mesmo lado. A frase da padaria aponta para outro lugar.
>
> Ninguém programou isso. O modelo foi treinado com uma quantidade enorme de pares de frases que significam a mesma coisa, até que frases parecidas recebessem números parecidos.
>
> O principal uso hoje é o RAG: você busca nos seus próprios documentos pelo significado e coloca os melhores trechos no prompt, para o modelo responder com base nos seus dados.

**[→]**

---

## 8. Explicando o código: embeddings

*0:45 · [4:30]*

**[→ passo 1]**

> O modelo de embeddings roda dentro da JVM, como uma dependência do Maven, pelo LangChain4j.

**[→ passo 2]**

> Para cada frase, `embed` devolve 384 números.

**[→ passo 3]**

> Depois eu comparo cada par de frases.

**[→ passo 4]**

> Esta é a similaridade de cosseno, escrita na mão. Primeiro, multiplico os dois vetores posição por posição e somo tudo.

**[→ passo 5]**

> Depois divido pelo tamanho dos dois, para que só a direção importe. Perto de 1 significa o mesmo significado; perto de 0 significa sem relação.
>
> Reparem que a comparação é só matemática. Todo o entendimento está em como o modelo gerou os números.

**[→]**

---

## 9. Cada token olha para os anteriores

*0:30 · [5:00]*

> O terceiro conceito é a atenção, só como intuição.
>
> Em "The server crashed because it ran out of memory", quando o modelo lê "it", ele dá um peso para cada token anterior. "server" recebe a maior parte da atenção, então o modelo sabe a que "it" se refere.
>
> Ele só olha para trás, nunca para frente. E um transformer faz isso com milhares de tokens, em muitas camadas.

**[→]**

---

## 10. Um token por vez, por probabilidade

*0:30 · [5:30]*

> O quarto conceito é o principal. O modelo não escreve uma resposta inteira. Ele prevê um token.
>
> Dado "The payment service is", ele dá uma probabilidade para cada próximo token possível, e "down" é o mais provável.
>
> A gente escolhe um, adiciona ao texto e roda o modelo de novo, até um token de parada. O quanto essa escolha é aleatória depende da temperatura. Antes, vamos ver esse loop no código.

**[→]**

---

## 11. Explicando o código: o modelo bigrama

*0:55 · [6:25]*

> Este é o menor modelo de linguagem possível: um modelo bigrama. Ele prevê o próximo caractere usando só o caractere atual.

**[→ passo 1]**

> O treinamento lê o texto em pares: o caractere atual e o próximo.

**[→ passo 2]**

> E o treinamento é só contar, num mapa de mapas. Treinado com um arquivo README, ele aprendeu que depois de "q" vem "u" 89% das vezes.

**[→ passo 3]**

> Para escolher o próximo caractere, cada contagem é elevada à potência de um dividido pela temperatura. Eu explico isso no próximo slide.

**[→ passo 4]**

> Depois vem um sorteio com pesos: caracteres com peso maior ganham mais vezes. Repita isso 300 vezes e você tem um texto.
>
> Um LLM de verdade troca a tabela de contagem por uma rede neural, mas o loop é o mesmo.

**[→]**

---

## 12. Quão aleatória é a próxima escolha?

*0:40 · [7:05]*

> Então o que é temperatura? É um número que controla o quanto a próxima escolha é aleatória. Antes de escolher, ela reajusta as probabilidades.
>
> Com temperatura baixa, o favorito quase sempre ganha, e o meu bigrama fica preso repetindo "the the the".
>
> Com 1, as escolhas seguem as chances que o modelo aprendeu, e saem pedaços que parecem palavras.
>
> Com temperatura alta, as barras ficam planas e as opções raras ganham uma chance real. Vira ruído.
>
> Então: temperatura baixa para tarefas exatas, como JSON ou extração, e mais alta para tarefas criativas.

**[→]**

---

## 13. Explicando o código: um LLM de verdade

*0:30 · [7:35]*

> Esta é a mesma ideia com um modelo de verdade, o Llama 3.2.

**[→ passo 1]**

> Um prompt com muitas respostas boas: sugerir um nome para uma biblioteca que lê logs.

**[→ passo 2]**

> Eu mando cinco vezes com temperatura 0 e cinco vezes com 1. Com 0, as respostas se repetem; com 1, elas mudam.

**[→ passo 3]**

> E a temperatura é só um campo na requisição.

**[→]**

---

## 14. O que significa "3 bilhões de parâmetros"?

*0:50 · [8:25]*

> Vocês sempre ouvem que um modelo tem 3 bilhões ou 70 bilhões de parâmetros. O que isso significa?
>
> Um parâmetro é um número que o modelo aprendeu no treinamento. O modelo é, basicamente, esses números.
>
> No meu bigrama, os parâmetros são as contagens: cerca de 900. O modelo de embeddings tem 22 milhões. O Llama 3.2 tem 3 bilhões, e os maiores modelos abertos têm centenas de bilhões. Reparem que a escala é logarítmica.
>
> Mais parâmetros guardam mais padrões, então o modelo consegue fazer mais, mas precisa de mais memória e custa mais para rodar.
>
> É por isso que o download do Llama tinha cerca de 2 gigabytes: 3 bilhões de números, cada um comprimido para mais ou menos meio byte.

**[→]**

---

## 15. De previsor de texto a assistente

*0:35 · [9:00]*

> Treinar significa ajustar esses parâmetros, um pouquinho de cada vez, para o modelo errar menos. Isso acontece em três etapas.
>
> Pré-treinamento: o jogo de prever o próximo token numa quantidade enorme de texto. É a maior parte do custo, e o resultado só completa texto.
>
> Ajuste por instruções: exemplos de perguntas e boas respostas, para ele aprender a responder.
>
> Feedback humano: pessoas avaliam as respostas e o modelo aprende o que elas preferem.
>
> Tudo isso acontece uma vez só, no laboratório. O que a gente faz é inferência: usar o modelo pronto.

**[→]**

---

## 16. O que muda no meu dia a dia

*0:20 · [9:20]*

> Para fechar: custo é token. Significado é vetor. Resposta é sorteio. E conhecimento é parâmetro.
>
> Se você quiser ir além, o próximo passo é chamar o modelo pelo código, com saída estruturada e uso de ferramentas.
>
> Obrigado! Alguma pergunta?

---

## Se estiver atrasado

- Slide 4 (tokenizer): pule o último parágrafo.
- Slide 9 (atenção): pule o último parágrafo.
- Slide 15 (treinamento): cite as três etapas e pule os detalhes.

Isso economiza cerca de 35 segundos.
