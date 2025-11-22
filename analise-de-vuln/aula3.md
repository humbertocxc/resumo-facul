Lição Atual: Ataques Internos
---
- Questão 1: É explorado pelo ataque SYN Flood:
    * Opções: Vulnerabilidade de potencial baixo no sistema operacional. / Execução de serviços TCP suscetíveis a ataques de negação de serviço. / Scanner de vulnerabilidades do firewall interno. / Transferência de informações por meio do protocolo ICMP.
    * Resposta Correta: **Execução de serviços TCP suscetíveis a ataques de negação de serviço.**
    * [cite_start]Explicação para Estudo: O ataque **SYN Flood** explora uma vulnerabilidade de potencial médio em serviços TCP que são suscetíveis a ataques de **Negação de Serviço (DOS)**[cite: 131]. [cite_start]O método consiste em inundar o alvo com pacotes SYN, excedendo o limite de conexões e impedindo o servidor de responder a novas requisições legítimas[cite: 133, 134]. [cite_start]A ferramenta utilizada para executar esse tipo de ataque é o **HPING 3**[cite: 135].
---
- Questão 2: Sobre o que acontece com o tráfego da rede durante o ARP Spoofing. Considere as alternativas:
    * I – Fica inalterado. II – É direcionado ao host original. III – É encaminhado para o destinatário falso. IV – É criptografado.
    * Opções: Apenas I. / Apenas II. / Apenas III. / Apenas IV.
    * Resposta Correta: **Apenas III. (É encaminhado para o destinatário falso)**.
    * [cite_start]Explicação para Estudo: No **ARP Spoofing**, o atacante manipula a tabela ARP para que todo o tráfego destinado a um host legítimo (geralmente o gateway) passe a ser encaminhado primeiramente para a máquina do invasor (o **destinatário falso**)[cite: 276, 281, 283]. Isso permite ao atacante monitorar e interceptar o tráfego da rede. [cite_start]Posteriormente, o invasor encaminha os pacotes para o destinatário verdadeiro para manter a comunicação ativa[cite: 285].
---
- Questão 3: É realizado no scanner de vulnerabilidades do controlador de domínio:
    * Opções: Identificação do estado das portas. / Ataque DOS. / Varredura de vulnerabilidades para geração de relatórios detalhados. / Scanner SYN.
    * Resposta Correta: **Varredura de vulnerabilidades para geração de relatórios detalhados.**
    * [cite_start]Explicação para Estudo: O objetivo do **scanner de vulnerabilidades** é realizar uma varredura aprofundada para **gerar relatórios detalhados**[cite: 248]. [cite_start]Esses relatórios compilam informações como boletins de ocorrências (ex: MS12-020), tipos de ataques possíveis e referências a bancos de dados (CVE e MSB), além de fornecer sugestões de mitigação[cite: 253, 254]. [cite_start]Este processo ocorre após o scanner de portas (Scanner SYN)[cite: 158].
---
- Questão 4: A respeito do ARP Spoofing. Considere as alternativas:
    * I – Ataque de falsificação de pacotes na camada 2. II – Scanner de portas. III – Ataque SYN Flood. IV – Scanner de vulnerabilidades.
    * Opções: Apenas I. / Apenas II. / Apenas III. / Apenas IV.
    * Resposta Correta: **Apenas I. (Ataque de falsificação de pacotes na camada 2)**.
    * [cite_start]Explicação para Estudo: O **ARP Spoofing** é classificado como um ataque de **falsificação de pacotes na Camada 2** (Camada de Enlace)[cite: 275]. [cite_start]Ele se aproveita da vulnerabilidade de serviços que não verificam a identidade do servidor a cada nova conexão[cite: 278]. As outras opções representam fases de reconhecimento (**Scanner de portas/vulnerabilidades**) ou um tipo diferente de ataque (**SYN Flood**) que opera em outra camada.
---
- Questão 5: É possível extrair usando o hping:
    * Opções: Dados de um arquivo específico no host de destino. / Senhas de autenticação dos usuários do sistema. / Informações detalhadas do firewall. / Configurações do roteador.
    * Resposta Correta: **Dados de um arquivo específico no host de destino.**
    * [cite_start]Explicação para Estudo: A ferramenta **HPING 3** possui uma opção que permite a transferência de informações utilizando o protocolo **ICMP**[cite: 150]. [cite_start]Essa capacidade é utilizada para **extrair dados de um arquivo específico no host de destino**[cite: 151]. [cite_start]Um exemplo prático citado é a extração de informações do diretório `/etc/passwd` em sistemas Linux, que contém dados de autenticação de usuários[cite: 152].
