Lição Atual: Instalação de Máquinas Virtuais (AULA-08-SISTEMAS-OPERACIONAIS-SEGUROS.pdf)
---
Questão 1:
Pergunta: Defina o conceito de virtualização?
Alternativas (Se aplicável):
    É a possibilidade de simular recursos de hardware numa máquina física hospedada em uma máquina virtual.
    É a possibilidade de simular recursos de hardware em uma máquina virtual hospedada em uma máquina física.
    É o recurso que permite gerência dos vários processos a serem executados.
    É uma estrutura que serve para armazenar informações do processo que está sendo executado.
Resposta Final: É a possibilidade de simular recursos de hardware em uma máquina virtual hospedada em uma máquina física.
[cite_start]Explicação Detalhada: A virtualização de servidores é um conceito que envolve o **compartilhamento de uma única máquina física** (host) [cite: 17][cite_start], permitindo que vários servidores virtuais (máquinas virtuais) operem nela[cite: 17, 18]. [cite_start]O conceito se baseia em **simular recursos de hardware** (como CPU, memória RAM e disco) [cite: 20] [cite_start]de um ambiente completo através de software (o Hypervisor), isolando esses ambientes e possibilitando a **execução de diversos sistemas operacionais em um mesmo hardware**[cite: 13, 30].
Fonte: AULA-08-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 3
---
Questão 2:
Pergunta: O que é uma máquina virtual?
Alternativas (Se aplicável):
    É um software que permite ao usuário realizar uma determinada tarefa, como por exemplo, editar um texto.
    É um sistema operacional emulado rodando como uma aplicação no seu computador.
    É um sistema operacional instalado em um computador
    É um sistema de gerenciamento de hardware que permite instalar e desinstalar drivers.
Resposta Final: É um sistema operacional emulado rodando como uma aplicação no seu computador.
[cite_start]Explicação Detalhada: Uma máquina virtual (VM) é o **servidor virtual** que é hospedado no hardware compartilhado[cite: 18]. [cite_start]Ela é um ambiente de hardware completo que é **simulado** (emulado) por software, no qual um **sistema operacional convidado** (Guest OS) é instalado e executado[cite: 29]. [cite_start]Em sistemas de virtualização hospedada (como o VirtualBox), a VM e seu sistema operacional convidado rodam como uma aplicação dentro do sistema operacional hospedeiro, mas são isolados umas das outras[cite: 30, 31].
Fonte: AULA-08-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 3
---
Questão 3:
Pergunta: Qual o nome da empresa que originalmente desenvolveu o VirtualBox, um software de virtualização amplamente utilizado?
Alternativas (Se aplicável):
    Oracle.
    Microsoft.
    Innotek.
    Sun microsystems.
Resposta Final: Innotek.
Explicação Detalhada: O VirtualBox, um dos sistemas de virtualização mais comuns, foi originalmente criado pela empresa **Innotek Systemberatung GmbH**. Após seu desenvolvimento inicial, a Innotek foi adquirida pela Sun Microsystems, que, por sua vez, foi posteriormente adquirida pela Oracle, que é a desenvolvedora e mantenedora atual do software.
Fonte: AULA-08-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 6 (Referência a Oracle VM VirtualBox) e Conhecimento Externo
---
Questão 4:
Pergunta: Qual a função de uma Virtual Machine Monitor (VMM)?
Alternativas (Se aplicável):
    Para armazenar informações do processo que está sendo executado.
    É um software que permite compartilhar arquivos e pastas salvos no disco rígido.
    É um sistema de gerenciamento de hardware que permite instalar e desinstalar drivers.
    Uma VMM é responsável pela virtualização e controle dos recursos compartilhados pelas máquinas virtuais, como processador e memória.
Resposta Final: Uma VMM é responsável pela virtualização e controle dos recursos compartilhados pelas máquinas virtuais, como processador e memória.
[cite_start]Explicação Detalhada: O VMM (*Virtual Machine Monitor*), também conhecido como **Hypervisor**, é o sistema operacional que atua como hospedeiro das máquinas virtuais[cite: 23, 24]. [cite_start]Ele é responsável por **definir as partes da máquina que serão virtualizadas** e **controlar os recursos** [cite: 25][cite_start], como memória e processador, que são alocados dinamicamente e compartilhados pelas máquinas virtuais, garantindo o isolamento e o desempenho[cite: 26, 30].
Fonte: AULA-08-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 3
---
Questão 5:
Pergunta: Qual a função do arquivo imagem (ISO) na instalação do sistema operacional em máquinas virtuais?
Alternativas (Se aplicável):
    Esse arquivo possui o instalador do sistema operacional e será lido durante a inicialização da máquina virtual quando nova.
    Esse arquivo é responsável pelas informações de drivers.
    São arquivos de texto com documentos que podem ser abertos no sistema operacional convidado.
    Esses arquivos permitem a gerência dos sistemas operacionais convidados.
Resposta Final: Esse arquivo possui o instalador do sistema operacional e será lido durante a inicialização da máquina virtual quando nova.
[cite_start]Explicação Detalhada: Para instalar um sistema operacional convidado, como o Microsoft Windows 7, é necessário ter um **arquivo de instalação no formato ISO**[cite: 131]. [cite_start]O arquivo ISO contém o **instalador do sistema operacional** e é configurado para ser lido durante o processo de **inicialização da máquina virtual**, simulando a inserção de um disco óptico para dar boot e iniciar o processo de instalação no disco rígido virtual[cite: 167, 169, 179].
Fonte: AULA-08-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 7
