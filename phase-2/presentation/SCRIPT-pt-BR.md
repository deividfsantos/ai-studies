# Como os LLMs funcionam por dentro — O que falar em cada slide

Tradução de `SCRIPT.md`. Os slides estão em inglês, então as frases de exemplo que aparecem na tela continuam em inglês.

Roteiro completo da apresentação, escrito para ser falado. Leva cerca de 10 minutos num ritmo normal de fala (cerca de 1.400 palavras na versão em inglês). Se você fala devagar, use os cortes do final.

- **[→]** significa apertar a seta para a direita. Nos slides de código, ela destaca o próximo passo, então fale a parte daquele passo depois de apertar.
- Os tempos são por slide; o total acumulado está entre colchetes.
- Você não precisa decorar palavra por palavra. Leia algumas vezes e guarde as frases principais.

---

## 1. Como os LLMs funcionam por dentro

*0:15 · [0:15]*

> Oi, pessoal. Hoje eu vou falar sobre como os grandes modelos de linguagem funcionam por dentro.
>
> Vou passar por seis conceitos. Para quatro deles eu escrevi um pequeno programa em Java, então depois de cada ideia eu mostro o código.

**[→]**

---

## 2. Por que o modelo responde, erra e custa o que custa?

*0:25 · [0:40]*

> Esta apresentação gira em torno de uma pergunta: por que o modelo responde, erra e custa o que custa?
>
> Estes são os seis conceitos: tokens, embeddings, atenção, previsão do próximo token, treinamento e limitações.
>
> Quatro deles têm um experimento em Java 21 puro, com um modelo local e sem API key. Atenção e treinamento são só intuição.

**[→]**

---

## 3. Modelos leem tokens, não palavras

*0:35 · [1:15]*

> Vamos começar pelos tokens. O modelo nunca vê palavras. O texto é cortado em tokens: um token pode ser uma palavra inteira, um pedaço de palavra ou um sinal de pontuação.
>
> Vejam a frase em português: "serviço" e "pagamento" são divididas em pedaços. Os tokenizers são treinados principalmente com texto em inglês, então outros idiomas costumam precisar de mais tokens.
>
> E isso importa porque tudo é medido em tokens: o preço, os limites de uso e a janela de contexto.

**[→]**

---

## 4. Mesmo significado, conta diferente

*0:35 · [1:50]*

> No meu primeiro experimento eu medi isso com o llama 3.2 rodando localmente.
>
> A mesma frase custa 14 tokens em inglês e 24 em português. São 71% a mais, para exatamente o mesmo significado.
>
> JSON é o mais caro: só 2,2 caracteres por token, porque cada aspas, chave e nome de campo vira um token.
>
> Então o idioma e o formato que você manda para um modelo são uma decisão de custo.

**[→]**

---

## 5. Explicando o código: contando tokens

*1:05 · [2:55]*

> Vamos ver como o programa conta tokens.

**[→ passo 1]**

> É um método só: entra um texto e sai um número.

**[→ passo 2]**

> Primeiro eu monto a requisição. Tem dois truques aqui. `raw: true` manda o texto do jeito que ele está, sem o template de chat, porque o template adicionaria tokens extras. E `num_predict: 1` diz para o modelo gerar só um token, porque eu só quero que ele leia a entrada.

**[→ passo 3]**

> Depois é um POST HTTP normal para o Ollama no localhost, usando o HttpClient que já vem no Java. Sem SDK, sem biblioteca.

**[→ passo 4]**

> A resposta do Ollama tem um campo chamado `prompt_eval_count`. Esse é exatamente o número de tokens que o modelo leu. Eu extraio com uma regex, e esse é o resultado.
>
> O método main só chama isso para cinco textos de exemplo e divide os caracteres pelos tokens.

**[→]**

---

## 6. O significado vira uma direção

*0:35 · [3:30]*

> O segundo conceito são os embeddings. Um modelo de embeddings transforma um texto num vetor, uma lista de números.
>
> A propriedade importante é esta: frases com significado parecido apontam numa direção parecida. "The server is down" e "The API is not responding" não têm nenhuma palavra importante em comum, mas apontam quase para o mesmo lado. Uma frase sobre uma padaria aponta para outro lugar.
>
> Nós medimos esse ângulo com a similaridade de cosseno. Essa é a base da busca semântica e do RAG.

**[→]**

---

## 7. Explicando o código: embeddings

*1:00 · [4:30]*

**[→ passo 1]**

> O modelo de embeddings roda dentro da JVM. É uma dependência do Maven, pelo LangChain4j. Sem servidor e sem API key.

**[→ passo 2]**

> Para cada uma das minhas dez frases, `embed` devolve um array de float com 384 números.

**[→ passo 3]**

> Depois eu comparo cada frase com todas as outras e guardo a mais parecida.

**[→ passo 4]**

> E aqui está a similaridade de cosseno, escrita na mão. Primeiro o produto escalar: multiplico os dois vetores posição por posição e somo tudo. O resultado é grande quando os dois vetores apontam para o mesmo lado.

**[→ passo 5]**

> Depois eu divido pelo tamanho dos dois vetores, para que só o ângulo importe, não o tamanho. É isso: umas oito linhas de código.
>
> O que a gente espera: as frases de queda do sistema se encontram, "deploy on Friday" combina com "release at the end of the week", e queda do sistema contra padaria fica perto de zero.

**[→]**

---

## 8. Cada token olha para os anteriores

*0:35 · [5:05]*

> O terceiro conceito, atenção, é só intuição.
>
> Na frase "The server crashed because it ran out of memory", quando o modelo processa a palavra "it", ele dá um peso para cada token anterior. Aqui "server" recebe a maior parte da atenção, então o modelo sabe a que "it" se refere.
>
> Duas coisas para notar: ele só olha para trás, nunca para frente. E comparem com o modelo bigrama que eu vou mostrar a seguir: o bigrama olha um caractere para trás. Um transformer olha milhares de tokens, através de muitas camadas.

**[→]**

---

## 9. Um token por vez, por probabilidade

*0:30 · [5:35]*

> O quarto conceito é o mais importante. O modelo não escreve uma resposta inteira. Ele prevê um token.
>
> Dado "The payment service is", ele dá uma probabilidade para cada próximo token possível. "down" é o mais provável.
>
> A gente escolhe um, adiciona ao texto e roda o modelo de novo. Sortear, adicionar, repetir, até um token de parada. Uma resposta longa é só esse loop, muitas vezes.

**[→]**

---

## 10. Explicando o código: o modelo bigrama

*1:15 · [6:50]*

> Para ver esse loop sem nenhuma mágica, eu construí o menor modelo de linguagem possível: um modelo bigrama. Ele prevê o próximo caractere usando só o caractere atual.

**[→ passo 1]**

> O treinamento lê o texto dois caracteres por vez: o atual e o próximo.

**[→ passo 2]**

> E o treinamento é só contar, num mapa de mapas: quantas vezes cada caractere vem depois de outro. Esse é o modelo inteiro. Treinado com um arquivo README, ele aprendeu que depois de "q" vem "u" 89% das vezes.

**[→ passo 3]**

> Para gerar texto, a gente sorteia a partir dessas contagens. A temperatura é só uma linha: cada contagem é elevada à potência de um dividido pela temperatura.

**[→ passo 4]**

> Depois vem um sorteio com pesos: eu sorteio um número aleatório até o total e vou subtraindo os pesos até ele acabar. O caractere onde ele para é o próximo. O programa repete isso 300 vezes para gerar texto.
>
> Um LLM de verdade troca essa tabela de contagem por uma rede neural, mas o loop de geração é a mesma ideia.

**[→]**

---

## 11. A temperatura muda as chances

*0:40 · [7:30]*

> Deixa eu mostrar o que a temperatura faz. *(Arraste o controle para a esquerda.)* Com temperatura baixa, a opção mais provável fica com quase tudo. *(Arraste para a direita.)* Com temperatura alta, as barras ficam mais parecidas e as opções raras ganham uma chance real.
>
> À direita está a saída real do meu modelo bigrama. Com 0,2 ele trava: "the the the". Com 1,0 ele gera pedaços que parecem palavras. Com 2,0 é só ruído.
>
> Existe outra configuração chamada top-p: ela só sorteia entre os tokens mais prováveis e corta a cauda longa.

**[→]**

---

## 12. Explicando o código: um LLM de verdade

*1:00 · [8:30]*

> O último experimento faz a mesma coisa com um modelo de verdade, o llama 3.2 no Ollama.

**[→ passo 1]**

> Um prompt com muitas respostas boas: sugerir um nome para uma biblioteca Java que lê arquivos de log.

**[→ passo 2]**

> Eu mando o mesmo prompt cinco vezes com temperatura 0 e cinco vezes com temperatura 1. Com 0, as respostas devem se repetir. Com 1, devem mudar.

**[→ passo 3]**

> E a temperatura é só um campo no JSON da requisição. É a mesma chamada HTTP do primeiro experimento.

**[→ passo 4]**

> A segunda parte testa alucinação. Eu pergunto sobre três coisas que não existem: um método Java, uma versão do Spring Boot e um artigo científico. A pergunta é: o modelo diz que não sabe, ou inventa uma resposta? Modelos pequenos muitas vezes respondem com total confiança.
>
> Minha regra prática: temperatura baixa para JSON, extração e classificação; temperatura mais alta para nomes e ideias.

**[→]**

---

## 13. De previsor de texto a assistente

*0:30 · [9:00]*

> O quinto conceito é o treinamento, em três etapas.
>
> Pré-treinamento: o mesmo jogo de prever o próximo token, numa quantidade enorme de texto da internet. O resultado só continua documentos.
>
> Ajuste por instruções: treinar com exemplos de pedidos e boas respostas, para ele aprender a seguir instruções.
>
> Alinhamento, com RLHF e Constitutional AI, deixa o modelo útil e seguro.
>
> Tudo isso acontece uma vez só, no laboratório, e é muito caro. O que a gente faz como engenheiro é inferência: usar o modelo pronto.

**[→]**

---

## 14. Texto plausível, não texto verdadeiro

*0:35 · [9:35]*

> O último conceito são as limitações, e todas vêm do mesmo fato: o modelo só continua o texto que recebe.
>
> Sem memória: cada chamada começa do zero. Um app de chat manda a conversa inteira de novo toda vez, e você paga por esses tokens.
>
> Alucinação: ele prevê o que soa certo, não o que é certo. É isso que o experimento com o método Java falso testa.
>
> Data de corte do conhecimento: o modelo fica congelado quando o treinamento termina. Qualquer coisa nova tem que entrar pelo prompt, por ferramentas ou por RAG.

**[→]**

---

## 15. O que muda no meu dia a dia

*0:20 · [9:55]*

> Para fechar, quatro coisas mudaram como eu uso essas ferramentas.
>
> Custo é token. Significado é vetor. Resposta é sorteio. E plausível não é verdadeiro.
>
> Se você quiser ir além, o próximo passo é chamar o modelo pelo código: pela API, com saída estruturada e uso de ferramentas.
>
> Obrigado! Alguma pergunta?

---

## Se estiver atrasado

- Slide 8 (atenção): fale só o primeiro parágrafo.
- Slide 13 (treinamento): cite as três etapas e pule os detalhes.
- Slide 11: pule a frase sobre top-p.

Isso economiza cerca de 40 segundos.
