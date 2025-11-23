Lição Atual: Estrutura de um Computador (AULA-02-SISTEMAS-OPERACIONAIS-SEGUROS.pdf)
---
Questão 1:
Pergunta: É possível trocar o processador Athlon 64 pelo Core i7 sem trocar a placa-mãe?
Alternativas (Se aplicável):
    Sim, porque são fabricados pelo mesmo fabricante, a Intel.
    Sim, porque são fabricados pelo mesmo fabricante, a AMD.
    Não, porque são de soquetes e fabricantes diferentes.
    Não, porque, mesmo sendo de mesmo fabricante, são de soquetes diferentes.
Resposta Final: Não, porque são de soquetes e fabricantes diferentes.
Explicação Detalhada: A compatibilidade entre um processador e uma placa-mãe é determinada pelo tipo de soquete (encaixe físico e elétrico) e pelo chipset da placa. O processador Athlon 64 é fabricado pela AMD, enquanto o Core i7 é fabricado pela Intel. [cite_start]Como o principal papel da placa-mãe é manter e permitir a comunicação entre a CPU e os demais componentes[cite: 30], processadores de fabricantes diferentes (AMD e Intel) usam arquiteturas e soquetes fundamentalmente distintos, impedindo a troca direta. A placa-mãe é o núcleo do PC, e a incompatibilidade de soquete e chipset torna a troca impossível sem a substituição de toda a placa.
Fonte: AULA-02-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 3, 4 e Conhecimento Externo
---
Questão 2:
Pergunta: O PC utiliza a memória para armazenar os programas e informações com os quais está trabalhando no momento. Como se chama esse tipo de memória?
Alternativas (Se aplicável):
    RAM (Random Access Memory).
    ROM (Random Only Memory).
    EPROM (Erasable Programmable Read-Only Memory).
    HD (Hard Disk).
Resposta Final: RAM (Random Access Memory).
[cite_start]Explicação Detalhada: A memória de Acesso Aleatório (RAM) é a memória principal do computador[cite: 51], desempenhando o papel crucial de armazenamento temporário de programas e dados que estão em uso ativo pelo processador. [cite_start]Ela permite a leitura e gravação rápida de dados [cite: 52] e é volátil. [cite_start]O gerenciamento eficiente da RAM pelo sistema operacional é fundamental para a velocidade e o desempenho do sistema, permitindo a execução suave e eficiente das tarefas computacionais[cite: 55].
Fonte: AULA-02-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 5
---
Questão 3:
Pergunta: Qual o tipo de memória ROM que permite apagar os dados e regravá-los por meio da emissão de luz ultravioleta?
Alternativas (Se aplicável):
    PROM (Programmable Read-Only Memory).
    EPROM (Erasable Programmable Read-Only Memory).
    CD-ROM/DVD-ROM.
    EEPROM (Electrically-Erasable Programmable Read-Only Memory).
Resposta Final: EPROM (Erasable Programmable Read-Only Memory).
Explicação Detalhada: A EPROM (Memória Somente de Leitura Programável e Apagável) é um tipo de chip de memória não volátil que pode ser apagado ao ser exposto à luz ultravioleta através de uma janela de quartzo, o que permite a regravação e reutilização do chip. Esse mecanismo de hardware é utilizado para armazenar firmware ou BIOS, essenciais para o boot do sistema, e difere das memórias de uso ativo do SO (RAM) ou das ROMs apagáveis eletricamente (EEPROM).
Fonte: Conhecimento Externo
---
Questão 4:
Pergunta: Quais são as funções cruciais desempenhadas pelo BIOS em um computador durante o processo de inicialização e operação do sistema?
Alternativas (Se aplicável):
    Controlar a iluminação RGB dos componentes do computador.
    Realizar overclock automático do processador.
    Iniciar e testar os componentes de hardware durante a inicialização.
    Fornecer suporte técnico remoto aos usuários.
Resposta Final: Iniciar e testar os componentes de hardware durante a inicialização.
[cite_start]Explicação Detalhada: O BIOS é um software específico e altamente acoplado a um hardware (firmware)[cite: 14]. Sua função crucial, realizada no momento do boot (inicialização), é executar o POST (Power-On Self-Test), que consiste em iniciar e testar todos os componentes de hardware essenciais do sistema (CPU, memória, vídeo). Somente após o BIOS garantir que o hardware está funcional é que ele carrega o bootloader para iniciar o Sistema Operacional.
Fonte: AULA-02-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 2 e Conhecimento Externo
---
Questão 5:
Pergunta: Ponte Norte, também conhecida como Northbridge, é responsável por várias funções fundamentais em um sistema computacional. Identifique a alternativa que representa uma dessas funções.
Alternativas (Se aplicável):
    Gerenciar a comunicação entre o processador e o disco rígido.
    Controlar a conexão entre a placa de vídeo e o monitor.
    Regular a temperatura do processador durante o funcionamento.
    Facilitar a comunicação entre a memória RAM e o processador.
Resposta Final: Facilitar a comunicação entre a memória RAM e o processador.
Explicação Detalhada: A Ponte Norte (Northbridge) é o componente do chipset responsável por gerenciar as comunicações de alta velocidade do sistema. [cite_start]Sua principal função é facilitar o tráfego de dados entre o Processador (CPU) e a Memória RAM, que é a memória principal do computador[cite: 51], além da placa de vídeo (em arquiteturas legadas). O Northbridge (ou o controlador de memória que hoje reside na CPU) garante que a CPU tenha acesso rápido aos dados ativos armazenados na RAM, sendo fundamental para o desempenho do sistema.
Fonte: AULA-02-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 3, 5 e Conhecimento Externo
