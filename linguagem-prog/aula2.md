Lição Atual: AULA 02 - Compilação e Interpretação
---
Questão 1:
Pergunta: Qual é a principal vantagem da implementação compilada de um programa?
Alternativas (Se aplicável):
 - Facilidade de depuração do código.
 - Portabilidade entre diferentes sistemas operacionais.
 - Execução rápida após a conclusão da tradução.
 - Flexibilidade na escrita do programa.
Resposta Final: Execução rápida após a conclusão da tradução.
Explicação Detalhada: A principal vantagem de um programa compilado é a alta eficiência de execução. Como o processo de compilação traduz integralmente o código-fonte de alto nível para a linguagem de máquina (código executável) de uma única vez, o custo de tradução é pago apenas no início. Isso permite que o programa seja executado repetidamente de forma rápida e otimizada, contrastando com a interpretação, onde cada linha é decodificada a cada execução.
Fonte: AULA-02-LINGUAGEM-DE-PROGRAMAÇÃO.pdf / Página 3
---
Questão 2:
Pergunta: A respeito do que é uma linguagem-fonte em relação a um compilador, considere as assertivas:
I. A linguagem de máquina para a qual o programa é traduzido.
II. A linguagem intermediária entre o programa-fonte e o código final.
III. A linguagem de programação que pode ser compilada.
IV. A linguagem original na qual o programa é escrito.
Assinale a alternativa CORRETA:
Alternativas (Se aplicável):
 - Apenas II.
 - Apenas I, II, III.
 - Apenas IV.
 - Apenas I.
Resposta Final: Apenas IV.
Explicação Detalhada: A linguagem-fonte (ou programa-fonte) é o código original, escrito em uma linguagem de programação de alto nível, que serve como entrada para o compilador ou interpretador. O compilador tem a função de transformar esse programa-fonte em um programa escrito em uma linguagem-alvo ou linguagem-objeto (frequentemente a linguagem de máquina).
Fonte: AULA-02-LINGUAGEM-DE-PROGRAMAÇÃO.pdf / Página 11 e 12
---
Questão 3:
Pergunta: Sobre a função de um analisador sintático em um compilador. Marque V para Verdadeiro e F para Falso:
( ) Agrupar os caracteres do programa-fonte em unidades léxicas.
( ) Verificar a presença de erros de tipo no programa.
( ) Construir estruturas hierárquicas que representam a estrutura sintática do programa.
( ) Gerar um programa intermediário em linguagem assembly.
Assinale a sequência correta CORRETA:
Alternativas (Se aplicável):
 - VVVV
 - FFVF
 - FVFV
 - FFFF
Resposta Final: FFVF
Explicação Detalhada: A função do analisador sintático é receber as unidades léxicas (tokens) do analisador léxico e construir as árvores de análise. Essas estruturas hierárquicas são cruciais para representar a organização e a validade sintática do código. Agrupar caracteres é função do analisador léxico, e verificar erros de tipo de dados é função do analisador semântico.
Fonte: AULA-02-LINGUAGEM-DE-PROGRAMAÇÃO.pdf / Página 4
---
Questão 4:
Pergunta: Sobre a otimização no contexto da compilação de programas, considere as alternativas:
I. Um processo que torna os programas maiores e mais lentos.
II. Uma etapa obrigatória durante a compilação.
III. Uma prática comumente desejada em cenários comerciais e industriais.
IV. Uma tarefa realizada pelo linkeditor.
Assinale a alternativa CORRETA:
Alternativas (Se aplicável):
 - Apenas II.
 - Apenas I, II, III.
 - Apenas IV.
 - Apenas III.
Resposta Final: Apenas III.
Explicação Detalhada: A otimização tem como objetivo aprimorar o programa, tornando-o mais conciso, rápido ou ambos. Embora seja uma etapa opcional em alguns contextos (como em laboratórios de ensino), ela é uma prática habitualmente desejada em cenários comerciais e industriais, onde a velocidade de execução do programa final é o fator mais importante e o custo de tempo da otimização compensa.
Fonte: AULA-02-LINGUAGEM-DE-PROGRAMAÇÃO.pdf / Página 6
---
Questão 5:
Pergunta: O que é vinculação no contexto da compilação de programas?
Alternativas (Se aplicável):
 - Um processo que torna os programas menores e mais rápidos.
 - A etapa em que o programa de usuário é conectado aos programas do sistema.
 - A execução direta da linguagem de máquina pelo hardware.
 - Um programa utilizado para preencher a tabela de símbolos.
Resposta Final: A etapa em que o programa de usuário é conectado aos programas do sistema.
Explicação Detalhada: A vinculação é o processo de unir o código de máquina gerado pelo compilador (programa de usuário) com os programas do sistema operacional e quaisquer programas de usuário previamente compilados (bibliotecas) que o programa requer. Essa união é feita pelo *link editor* e é essencial para criar o módulo de carga, ou imagem executável, que pode ser carregado na memória e executado.
Fonte: AULA-02-LINGUAGEM-DE-PROGRAMAÇÃO.pdf / Página 6
