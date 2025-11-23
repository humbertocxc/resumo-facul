Lição Atual: Componentes de um Sistema Operacional & Gerenciamento de Arquivos AULA-05
Questão 6:
Pergunta: Qual é a finalidade do gerenciamento de arquivos em um sistema operacional?
Alternativas (Se aplicável):
    Realizar operações de E/S em arquivos.
    Controlar o acesso concorrente aos arquivos.
    Organizar os dados de maneira eficiente.
    Fornecer operações básicas de manipulação de arquivos.
Resposta Final: Organizar os dados de maneira eficiente.
[cite_start]Explicação Detalhada: O gerenciamento eficiente de arquivos é parte essencial do SO, com o objetivo de autorizar que os usuários armazenem, **organizem e acessem seus dados de maneira eficaz**[cite: 17]. [cite_start]Isso é feito ao fornecer uma camada de abstração sobre o armazenamento secundário, permitindo que os usuários interajam com os arquivos de maneira conveniente, sem se preocupar com os detalhes de implementação do dispositivo de armazenamento subjacente[cite: 19]. A organização eficiente é a meta principal que beneficia a usabilidade e o desempenho.
Fonte: AULA-05-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 3
---
Questão 7:
Pergunta: O que uma chamada de sistema para operações de E/S em um arquivo deve fornecer?
Alternativas (Se aplicável):
    Identificador de arquivo aberto, endereço de memória e quantidade de dados.
    Tipo de arquivo, tamanho e proteção.
    Operação de E/S, identificador de arquivo aberto e endereço de memória.
    Nome do arquivo, localização e timestamps.
Resposta Final: Operação de E/S, identificador de arquivo aberto e endereço de memória.
Explicação Detalhada: Para o kernel realizar uma operação de Entrada/Saída (E/S) em um arquivo, a chamada de sistema deve fornecer as informações essenciais para o controle da operação. [cite_start]O processo solicitante especifica a **Operação de E/S** (leitura ou gravação) [cite: 31][cite_start], o **Identificador de arquivo aberto** (para indicar qual arquivo operar) [cite: 34][cite_start], e o **Endereço de memória** (no espaço de endereçamento do processo) de/para onde os dados serão transferidos[cite: 35]. A **quantidade de dados** também é necessária, mas a alternativa listada captura os três elementos primários de endereçamento e controle.
Fonte: AULA-05-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 4
---
Questão 8:
Pergunta: Quais são os atributos comuns de um arquivo?
Alternativas (Se aplicável):
    Nome, tipo e tamanho.
    Identificador, localização e proteção.
    Timestamps, identificação do usuário e tamanho.
    Nome, identificador e localização.
Resposta Final: Nome, identificador e localização.
Explicação Detalhada: O texto lista vários atributos que fornecem informações adicionais sobre os arquivos. [cite_start]A alternativa correta é a única que contém um subconjunto de atributos listados explicitamente na seção "Atributos de Arquivo" da lição: **Nome** (para identificação legível) [cite: 91][cite_start], **Identificador** (tag numérica ilegível) [cite: 92][cite_start], e **Localização** (ponteiro para o dispositivo físico)[cite: 94].
Fonte: AULA-05-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 7
---
Questão 9:
Pergunta: Qual é a função dos diretórios em um sistema operacional?
Alternativas (Se aplicável):
    Armazenar arquivos de diferentes tipos.
    Fornecer uma visão lógica uniforme dos dispositivos de armazenamento.
    Controlar o acesso aos arquivos com base em permissões.
    Organizar hierarquicamente os arquivos e facilitar sua localização.
Resposta Final: Organizar hierarquicamente os arquivos e facilitar sua localização.
Explicação Detalhada: Os diretórios são uma abstração que organiza o sistema de arquivos. [cite_start]Sua função principal é ser uma tabela de símbolos que mapeia nomes de arquivos, e o seu uso permite uma **organização hierárquica dos arquivos**, que, por sua vez, facilita a **navegação e a localização de informações** no sistema[cite: 129, 130]. Esta estrutura em árvore melhora a usabilidade e a eficácia do SO.
Fonte: AULA-05-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 8
---
Questão 10:
Pergunta: O que os mecanismos de proteção de arquivos controlam?
Alternativas (Se aplicável):
    A capacidade de adicionar informações ao final do arquivo.
    As operações de leitura, escrita e execução em arquivos.
    A exclusão de arquivos e a liberação de espaço ocupado.
    A alteração dos atributos do arquivo, como permissões de acesso
Resposta Final: As operações de leitura, escrita e execução em arquivos.
[cite_start]Explicação Detalhada: Os mecanismos de proteção são essenciais para o **Controle de Acesso (DAC)** e garantem que apenas usuários autorizados possam realizar operações nos arquivos[cite: 133]. [cite_start]O texto lista explicitamente o controle sobre a **Leitura**, **Escrita** e **Execução** [cite: 135, 136, 137] como os tipos de acesso que podem ser controlados. Embora outras operações (como acrescentar, excluir e alterar atributos) também possam ser controladas, o conjunto Leitura, Escrita e Execução representa o núcleo das permissões de acesso controladas pelo SO.
Fonte: AULA-05-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 9
