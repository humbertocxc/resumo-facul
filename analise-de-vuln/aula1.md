Lição Atual: Tipos de Ataques Cibernéticos
---
- Questão 1: Quais as quatro categorias principais em que os ataques são classificados quanto aos resultados?
    * Opções: Acesso, autenticação, interceptação, modificação. / Interrupção, interceptação, modificação, fabricação. / Passivo, ativo, interno, externo. / DNS, IP, ARP, cache.
    * Resposta Correta: **Interrupção, interceptação, modificação, fabricação.**
    * [cite_start]Explicação para Estudo: Estas são as classificações baseadas nos resultados que os ataques produzem[cite: 18]. [cite_start]Interrupção desativa serviços[cite: 19]; [cite_start]Interceptação acessa dados trocados na rede[cite: 19]; [cite_start]Modificação altera informações [cite: 20][cite_start]; e Fabricação compromete a autenticidade[cite: 20].
---
- Questão 2: A respeito da técnica conhecida como sniffing. Considere as assertivas:
    * I – Envenenamento de cache DNS. II – Falsificação de pacotes. III – Engenharia social. IV – Captura e análise de pacotes.
    * Opções: Apenas I. / Apenas II. / Apenas III. / Apenas IV.
    * Resposta Correta: **Apenas IV. (Captura e análise de pacotes)**.
    * [cite_start]Explicação para Estudo: Sniffing é a técnica de **captura e análise de pacotes** [cite: 29][cite_start], sendo uma forma de ataque passivo[cite: 22, 29]. [cite_start]Ele permite que um host não-destinatário acesse informações que circulam na rede, muitas vezes explorando o **modo promíscuo** da interface de rede[cite: 32]. [cite_start]O software mais reconhecido para essa prática é o **Wireshark**[cite: 33].
---
- Questão 3: Caracteriza um ataque de injeção de DLL:
    * Opções: Sobrecarrega o servidor com requisições legítimas. / Inserção de código malicioso em uma DLL. / Modifica áreas estáticas do espaço de endereços de memória. / Envenenamento do cache de um servidor DNS.
    * Resposta Correta: **Inserção de código malicioso em uma DLL.**
    * [cite_start]Explicação para Estudo: O ataque de Injeção de DLL tem o propósito de **inserir um código malicioso em uma Biblioteca de Vínculo Dinâmico (DLL)**[cite: 95]. [cite_start]Quando o software legítimo invoca a DLL infectada, o código malicioso é executado[cite: 96]. [cite_start]Os possíveis resultados incluem Buffer Overflow, negação de serviço (DOS) e elevação de privilégios[cite: 97].
---
- Questão 4: Com base na conceituação de ARP Spoofing, considere as alternativas:
    * I – Inserção de código malicioso em uma DLL. II – Captura e análise de pacotes. III – Criação de pacotes IP com informações falsas. IV – Intercepção do tráfego e alteração de dados na tabela ARP.
    * Opções: Apenas I. / Apenas II. / Apenas III. / Apenas IV.
    * Resposta Correta: **Apenas IV. (Intercepção do tráfego e alteração de dados na tabela ARP)**.
    * [cite_start]Explicação para Estudo: ARP Spoofing é uma variação do IP Spoofing que se caracteriza pela **intercepção do tráfego e alteração de dados na tabela ARP**[cite: 52]. [cite_start]Isso substitui o endereço MAC original pelo do invasor, fazendo com que o tráfego destinado a um determinado IP seja encaminhado para o atacante[cite: 53]. [cite_start]O ataque se aproveita da falta de autenticação de remetente[cite: 51].
---
- Questão 5: Caracteriza os ataques de interrupção:
    * Opções: Desativam serviços, levando-os à reinicialização. / Permitem ao atacante se posicionar entre computadores da rede. / Envolvem acesso não autorizado a recursos do sistema. / Comprometem a autenticidade do sistema.
    * Resposta Correta: **Desativam serviços, levando-os à reinicialização.**
    * [cite_start]Explicação para Estudo: Ataques de interrupção são definidos como ações que **desativam serviços, levando-os à reinicialização**[cite: 19]. [cite_start]O foco é a indisponibilidade ou paralisação do serviço alvo, o que é distinto da Interceptação (posicionamento entre computadores) [cite: 19] [cite_start]e Modificação (acesso não autorizado a recursos do sistema)[cite: 20].
