Lição Atual: Sistemas Operacionais Seguros
---
Questão 1:
Pergunta: Em sistemas operacionais que possuem uma GUI (Graphical User Interface), como o Windows, um clique pode ativar e executar uma tarefa. Qual afirmativa sobre a função de um GUI está correta?
Alternativas (Se aplicável):
    Não existe GUI em sistemas operacionais.
    GUI funciona como interpretador de comandos para o sistema operacional, que deve tratar sua operação de forma totalmente distinta.
    Para o sistema operacional, o comando proveniente de um GUI funciona diferente do comando oriundo de um prompt de comando.
    GUI funciona como simples interpretador de comandos para o sistema operacional.
Resposta Final: GUI funciona como simples interpretador de comandos para o sistema operacional.
[cite_start]Explicação Detalhada: A Interface Gráfica do Usuário (GUI) é a camada que facilita a interação com o programa, traduzindo as ações do usuário (como cliques) em comandos ou chamadas de sistema que o kernel (Sistema Operacional) pode processar[cite: 130]. [cite_start]A GUI atua como uma forma de interpretador, convertendo a intenção gráfica do usuário em uma solicitação de serviço que, para o kernel, é fundamentalmente a mesma que viria de um prompt de comando, pois ambas resultam em uma chamada de sistema (system call) para a execução da tarefa, como gerenciamento de processos ou I/O[cite: 46, 49].
Fonte: AULA-01-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 5 (Figura 1), Página 10 e Conhecimento Externo
---
Questão 2:
Pergunta: Um descritor de arquivo é uma estrutura de dados usada pelos sistemas operacionais para identificar e controlar o acesso a um arquivo aberto por um programa. Ele é uma representação numérica do arquivo que fornece informações sobre seu estado e permite a manipulação das operações de leitura, gravação e posicionamento no arquivo.
Alternativas (Se aplicável):
    Um identificador numérico usado para representar um arquivo aberto por um programa.
    Um arquivo de texto contendo informações descritivas sobre um determinado arquivo.
    Um conjunto de permissões de acesso atribuídas a um arquivo em um sistema operacional.
    Uma sequência de caracteres usada para nomear um arquivo em um sistema de arquivos.
Resposta Final: Um identificador numérico usado para representar um arquivo aberto por um programa.
Explicação Detalhada: O descritor de arquivo é um conceito de segurança e gerenciamento de I/O (Entrada/Saída) do kernel, sendo um pequeno número inteiro (identificador numérico) usado para indexar a Tabela de Arquivos Abertos do sistema. Este mecanismo permite ao sistema operacional rastrear de forma eficiente o estado (ponteiro de leitura/escrita, permissões) e controlar o acesso a um arquivo enquanto ele está sendo manipulado por um processo, garantindo a integridade e o controle de acesso sobre os dados.
Fonte: Conhecimento Externo
---
Questão 3:
Pergunta: Marque a alternativa que descreve corretamente o nome do caminho absoluto para acesso ao último diretório da hierarquia que está na imagem abaixo: [Imagem de uma hierarquia de diretórios do Windows: Unidade (F:) -> Usuários -> Administrador -> Docs]
Alternativas (Se aplicável):
    \DOCS
    Unidade\Usuários\Administrador\Docs.
    F:\Usuários\Administrador\Docs.
    F - Usuário - Administrador - Docs.
Resposta Final: F:\Usuários\Administrador\Docs.
Explicação Detalhada: O caminho absoluto é a localização completa de um diretório ou arquivo a partir da raiz do sistema. Em sistemas operacionais baseados em Windows (indicado pela letra de unidade seguida por dois pontos), o caminho absoluto começa com a letra da unidade (**F:**) e utiliza a barra invertida ($\setminus$) como separador de diretórios. A hierarquia apresentada é **F:** $\rightarrow$ **Usuários** $\rightarrow$ **Administrador** $\rightarrow$ **Docs**, resultando no caminho completo **F:\Usuários\Administrador\Docs**.
Fonte: Conhecimento Externo
---
Questão 4:
Pergunta: Um processo que esteja se comunicando com outro processo em um computador diferente faz isso enviando mensagens através da rede. Para evitar a possibilidade da perda de uma mensagem, ou de sua resposta, o que faz o sistema operacional remetente?
Alternativas (Se aplicável):
    O sistema remetente aguarda alguns segundos especificados para que ele cancele a transmissão da mensagem caso nenhum sinal de confirmação tenha sido recebido.
    O sistema fica esperando a resposta até que o usuário tente encerrar o processo manualmente.
    O sistema remetente guarda um log de respostas na memória, aguardando sempre a resposta sem retransmitir a mensagem.
    O sistema remetente pode solicitar que seu próprio sistema operacional o notifique, após alguns segundos especificados, para que ele retransmita a mensagem caso nenhum sinal de confirmação tenha sido recebido.
Resposta Final: O sistema remetente pode solicitar que seu próprio sistema operacional o notifique, após alguns segundos especificados, para que ele retransmita a mensagem caso nenhum sinal de confirmação tenha sido recebido.
Explicação Detalhada: O mecanismo descrito é o de **Timeout e Retransmissão**, essencial para a confiabilidade na Comunicação Interprocessual (IPC) via rede. O processo solicita ao kernel (Sistema Operacional) que configure um temporizador (timeout) após o envio da mensagem. Se o ACK (Confirmação) não for recebido antes do tempo limite, o kernel notifica o processo (ou gerencia a retransmissão em nome dele) para reenviar a mensagem. [cite_start]Este é um mecanismo de **tolerância a falhas** do protocolo de rede, sendo implementado pelas rotinas de I/O do kernel[cite: 67].
Fonte: Conhecimento Externo
---
Questão 5:
Pergunta: Em um exemplo prático, para um usuário criar um diretório para guardar arquivos de trabalho, marque a alternativa que demonstra o que ocorre no sistema para que esta solicitação seja atendida.
Alternativas (Se aplicável):
    É necessária uma chamada de sistema para criar diretório.
    É necessário o envio do sinal de alarme para parar outro processo.
    O sistema operacional verificará se há espaço de processo para execução desta tarefa, do contrário, não executa enquanto o sistema não for reiniciado.
    O sistema operacional verificará se há espaço de processo para execução desta tarefa.
Resposta Final: É necessária uma chamada de sistema para criar diretório.
Explicação Detalhada: A criação de um diretório é uma operação de I/O que manipula o sistema de arquivos, um recurso de hardware controlado pelo kernel. Para manter o **privilégio mínimo** e a segurança do sistema, programas no modo usuário (aplicações, shell, GUI) não podem acessar o hardware diretamente. [cite_start]Em vez disso, eles devem usar uma **chamada de sistema (system call)**, que é a interface programática que solicita ao kernel (executando em modo privilegiado) que realize a operação (e verifique as permissões de acesso) em nome do usuário[cite: 46, 49].
Fonte: Conhecimento Externo
