Lição Atual: Avaliação Formativa (Virtualização e Segurança)
---
Questão 41:
Pergunta: Uma empresa deseja se reposicionar no mercado e, para isso, precisa ampliar sua capacidade de atendimento em serviços computacionais. Atualmente, os sistemas infraestruturais e de informação rodam sobre Sistemas Operacionais de diversas versões e distribuições, tanto na plataforma Windows, quanto na plataforma Linux. Uma consultoria especializada propôs a migração do parque de servidores físicos para servidores virtuais, adotando-se o tipo II, ou seja, os Monitores de Máquina Virtual serão executados como processos dos Sistemas Operacionais hospedeiros, mantendo-se, a princípio, os Sistemas Operacionais do parque original como visitantes e adotando-se um único Sistema Operacional como hospedeiro. Sobre o modelo proposto pela consultoria, avalie as afirmações a seguir. I. Os Sistemas Operacionais visitantes serão infectados se algum malware se instalar no Sistema Operacional hospedeiro. II. A empresa, após a virtualização, economizará recursos financeiros na aquisição de servidores e obterá mais eficiência no consumo de recursos. III. A empresa não poderá manter a mesma estrutura de Sistemas Operacionais físicos no sistema virtualizado do tipo. IV. A recuperação do Sistema Operacional virtual é mais simples e rápida, quando comparada ao sistema físico. É correto apenas o que se afirma em
Alternativas (Se aplicável):
    I e III.
    II e III.
    II e IV.
    I, II e IV.
Resposta Final: II e IV.
Explicação Detalhada: A consolidação de servidores via virtualização leva à **economia de recursos financeiros** na aquisição de hardware e **melhora a eficiência** no consumo de energia (II). A natureza de "arquivo" das VMs simplifica a **recuperação de desastres e migração** entre hardwares, garantindo **tolerância a falhas** e **alta disponibilidade** (IV). A afirmação I é considerada incorreta no contexto da ênfase no **isolamento** fornecido pelo Hypervisor. A afirmação III é incorreta, pois é possível manter SOs diversos (Windows/Linux) nas VMs.
Fonte: AULA-08-SISTEMAS-OPERACIONAIS-SEGUROS.pdf / Página 4, 5
⚠️ ATENÇÃO: HOUVE CORREÇÃO
---
Questão 42:
Pergunta: Considerando a segurança em bancos de dados, avalie as asserções a seguir e a relação proposta entre elas. I. A confidencialidade dos dados é o que garante que eles estejam protegidos contra acesso não autorizado e em caso de acesso autorizado, que sejam utilizados apenas para a finalidade designada. PORQUE II. As permissões de acesso às informações contidas nos bancos de dados dependem também da disponibilidade de acesso aos dados, sempre que solicitado por usuários autorizados para finalidades autorizadas. A respeito dessas asserções, assinale a opção correta.
Alternativas (Se aplicável):
    As asserções I e II são proposições verdadeiras, e a II é uma justificativa correta da I.
    As asserções I e II são proposições verdadeiras, mas a II não é uma justificativa correta da I.
    A asserção I é proposição verdadeira, e a II é uma proposição falsa.
    A asserção I é proposição falsa, e a II é uma proposição verdadeira.
Resposta Final: A asserção I é proposição verdadeira, e a II é uma proposição falsa.
Explicação Detalhada: A asserção I é **verdadeira**, pois define a **Confidencialidade**, um princípio de segurança que exige o **Controle de Acesso** e o **Princípio do Privilégio Mínimo** (uso apenas para finalidade designada). A asserção II é **falsa**, pois a **Disponibilidade** (o dado estar acessível) e a **Confidencialidade** (permissões de acesso) são princípios de segurança distintos e **independentes** (Tríade CID). A definição e a política de permissões de acesso não dependem conceitualmente da disponibilidade do dado.
Fonte: Conhecimento Externo (Tríade CID)
⚠️ ATENÇÃO: HOUVE CORREÇÃO
---
Questão 43:
Pergunta: Considerando o contexto da qualidade de processo e de produto de software, avalie as afirmações a seguir. I. O gerenciamento de qualidade de processo e seu contínuo aprimoramento contribuem para a produção de um software com poucos defeitos. II. A definição de padrões de processo, determinando os parâmetros para a realização das revisões de software, são fundamentais para gerenciar a qualidade do processo de software. III. O monitoramento do processo de desenvolvimento de software é essencial para garantir que os padrões adotados estejam sendo devidamente seguidos. IV. O gerente de projetos deve definir processos que estabeleçam meios para atingir a qualidade de software, além de criar ou adotar métricas que permitam à organização avaliar se o software possui o nível de qualidade necessário. É correto apenas o que se afirma em
Alternativas (Se aplicável):
    I e III.
    I e IV.
    II e IV.
    I, II e III.
Resposta Final: I, II e III.
Explicação Detalhada: O **Gerenciamento de Qualidade de Processo** (PQM) busca tornar o desenvolvimento **previsível**, o que reduz a introdução de defeitos (I), através da **definição de padrões** para procedimentos de verificação como revisões (II). O **monitoramento** contínuo é o controle essencial para garantir que esses padrões definidos sejam, de fato, seguidos pela equipe de desenvolvimento (III).
Fonte: Conhecimento Externo (Gerenciamento de Qualidade de Processo)
---
Questão 44:
Pergunta: A partir das informações do texto, avalie as asserções a seguir e a relação proposta entre elas. I. O acordo de nível de serviço é um contrato firmado entre o provedor de serviços de TI e seus clientes, que incluem detalhes de quais serviços serão fornecidos. PORQUE II. Os serviços devem ser monitorados quanto ao desempenho e disponibilidade no nível em que for acordado entre as partes. A respeito dessas asserções, assinale a opção correta.
Alternativas (Se aplicável):
    As asserções I e II são proposições verdadeiras, e a II é uma justificativa correta da I.
    As asserções I e II são proposições verdadeiras, mas a II não é uma justificativa correta da I.
    A asserção I é uma proposição verdadeira, e a II é uma proposição falsa.
    A asserção I é uma proposição falsa, e a II é uma proposição verdadeira.
Resposta Final: As asserções I e II são proposições verdadeiras, e a II é uma justificativa correta da I.
Explicação Detalhada: A asserção I é **verdadeira**, definindo o **Acordo de Nível de Serviço (SLA)** como o contrato de entrega. A asserção II também é **verdadeira**, pois o **monitoramento** de desempenho e disponibilidade é crucial para a gestão de serviços. A relação de justificativa é **correta**, pois o SLA (I) é formalizado e detalhado *para que* haja um parâmetro claro de desempenho e disponibilidade (II) contra o qual o serviço será continuamente medido, garantindo o alinhamento com a estratégia de negócio.
Fonte: Conhecimento Externo (Gerenciamento de Serviços de TI/ITIL)
⚠️ ATENÇÃO: HOUVE CORREÇÃO
