# C1NC0

Painel de indícios desenvolvido em equipe durante um desafio de sete semanas da residência em IA. A ideia era dar ao leitor um ponto de partida para investigar uma notícia. A conclusão fica com quem lê.

## Da URL à checagem

Ao receber uma URL, o sistema acessa a notícia e extrai características do texto, como o número de palavras. O classificador avalia essas características a partir dos padrões aprendidos com notícias rotuladas durante o treinamento.

O painel destaca trechos que merecem checagem. Diante de um dado citado na matéria, por exemplo, o leitor pode procurar a publicação original, conferir quem divulgou o número e verificar se outras fontes o corroboram.

## Como chegamos ao modelo

Definimos uma metodologia, escolhemos um conjunto de notícias e preparamos os dados para testar modelos supervisionados. Também experimentamos modelos não supervisionados. Fizemos uma análise exploratória dos dados e revisamos o projeto antes da entrega.

Fiquei responsável pelo Naive Bayes, o classificador supervisionado que a equipe escolheu para a versão final. Também participei da integração da interface em React com a API em Python e trabalhei na leitura guiada de autoria, datas e links.

## Equipe e versões

O trabalho original está no [repositório da equipe](https://github.com/GuiPreventi/C1NC0). O [meu repositório](https://github.com/yguioliveira/c1nc0) inclui melhorias que fiz depois da entrega.

[Demo](https://c1nc0.vercel.app) · [Voltar aos projetos](../README.md#projetos)
