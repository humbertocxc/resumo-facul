Lição Atual: Revisão de Criptografia e Segurança de Sistemas
---
Questão 1:
Pergunta: Com base no texto sobre a criptografia de ponta a ponta do WhatsApp e considerando os conceitos de segurança e criptografia, avalie as afirmações.
Resposta Final: I, II e IV (corretas)
Explicação Detalhada: As assertivas I, II e IV estão corretas:
I - A **Autenticidade** é verificada usando a **chave pública** do remetente (princípio da Assinatura Digital).
II - O uso de um **vetor de inicialização (IV)** variável é uma estratégia correta para gerar chaves diferentes a cada mensagem, ocultando padrões e prevenindo **ataques de reprodução**.
IV - O algoritmo **SHA-256** é uma função **hash** que garante a **Integridade** da mensagem, permitindo detectar alterações ao comparar os valores de hash.
A assertiva III está incorreta, pois o AES (simétrico) utiliza uma única chave, não um par de chaves (que é característica da criptografia assimétrica).
Fonte: V2-AVALIAÇÃO-FORMATIVA.pdf / AULA-4-CRIPTOGRAFIA.pdf
---
Questão 2:
Pergunta: O algoritmo DES cifra blocos de 64 bits utilizando chaves simétricas de 56 bits... Para que o 3DES seja capaz de decifrar mensagens cifradas com o DES, sua implementação deve ser...
Resposta Final: D (Opção que afirma $k_a = k_b = k_c$)
Explicação Detalhada: O algoritmo **Triple DES (3DES)** precisa ser implementado no modo **Encrypt-Decrypt-Encrypt (E-D-E)** para garantir a **compatibilidade reversa** com o **DES** simples. Para que o 3DES se comporte como um DES, todas as três chaves utilizadas (kₐ, kᵦ, k꜀) devem ser **iguais**. Esta condição matemática faz com que a operação tripla se reduza a uma única cifragem, o que permite que a função de decifragem do 3DES decifre mensagens criptografadas apenas com o DES.
Fonte: Conhecimento Técnico (3DES EDE)
---
Questão 3:
Pergunta: Entre os aspectos importantes relativos à segurança de sistemas de informação, inclui-se...
Resposta Final: Todos os itens estão corretos
Explicação Detalhada: Todos os itens são essenciais para a segurança de sistemas de informação:
I - **Proteção de Dados** (Senhas e Criptografia Forte) é fundamental para a **Confidencialidade**.
II - **Plano de Recuperação de Desastres** e **Backups** são cruciais para a **Disponibilidade** dos serviços.
III - **Firewalls** e **Mecanismos de Detecção de Intrusão (IDS)** são barreiras e ferramentas de monitoramento ativas, respectivamente, para proteger os sistemas.
Fonte: AULA-1-CRIPTOGRAFIA.pdf / AULA-6-CRIPTOGRAFIA.pdf
---
Questão 4:
Pergunta: Ao se realizar o acesso a um servidor WWW usando o protocolo HTTPS, uma sessão SSL é estabelecida... Em relação ao acesso HTTP, sem SSL, que serviços de segurança são providos para o usuário?
Resposta Final: Autenticação do servidor e confidencialidade das transmissões
Explicação Detalhada: O protocolo **HTTPS** (que usa SSL/TLS sobre o HTTP) adiciona os serviços de segurança que faltam no HTTP simples. Os principais serviços de segurança providos pelo SSL/TLS são: a **Confidencialidade das transmissões** (garantida pela criptografia simétrica do conteúdo) e a **Autenticação do servidor** (garantida pelo certificado digital e criptografia assimétrica, que prova a identidade do site). O HTTP simples (sem SSL) não fornece nenhum desses serviços.
Fonte: Conhecimento Técnico (Protocolo HTTPS/SSL/TLS)
