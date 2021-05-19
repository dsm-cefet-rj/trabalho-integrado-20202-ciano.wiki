# Sumário
- [Sumário](#sumário)
- [Sobre](#sobre)
- [Aspectos de Segurança e Performance em Geral](#aspectos-de-segurança-e-performance-em-geral)
  - [Discussão sobre o projeto](#discussão-sobre-o-projeto)
  - [Metas de Performance](#metas-de-performance)
  - [Metas de Segurança](#metas-de-segurança)
- [Testes de Performance](#testes-de-performance)
  - [Tela Inicial](#tela-inicial)
  - [Tela de Login](#tela-de-login)
  - [Tela de Menu do Bibliotecário](#tela-de-menu-do-bibliotecário)
  - [Tela de Menu do Usuário](#tela-de-menu-do-usuário)
- [Testes de Segurança](#testes-de-segurança)
  - [Broken Authentication](#broken-authentication)
  - [Sensitive Data Exposure](#sensitive-data-exposure)
  - [Broken Access Control](#broken-access-control)
  - [Using Components with Known Vulnerabilities](#using-components-with-known-vulnerabilities)
- [Sugestões](#sugestões)
  - [Issues de Segurança](#issues-de-segurança)
  - [Issues de Performance](#issues-de-performance)
  - [Issues de Arquitetura](#issues-de-arquitetura)
- [Lista de verificação](#lista-de-verificação)
  - [Captura de Requisitos](#captura-de-requisitos)
  - [Definição de Arquitetura](#definição-de-arquitetura)
  - [Checklist de Segurança](#checklist-de-segurança)
# Sobre
Essa página busca apresentar o relatório de segurança e performance.
# Aspectos de Segurança e Performance em Geral
Resumo de informações sobre segurança e performance para o desenvolvimento do relatório.
## [Discussão sobre o projeto](https://www.youtube.com/watch?v=ZB8KBV59Rxk)
[Link para o youtube](https://www.youtube.com/watch?v=ZB8KBV59Rxk).
Perguntas discutidas:
1.  Do que se trata o projeto em geral?
2.  Qual o número de usuários cadastrado esperado?
3.  Qual o número de usuários simultâneos esperado?
4.  Qual é a operação/caso de uso mais utilizado no sistema?
5.  Haverá alguma informação sigilosa?
6.  As rotas serão privadas ou públicas?
7.  Como que o processo de autenticação é realizada?
8.  Haverá alguma meta mínima de carregamento/renderização da página?
9.  Qual será a disponibilidade do sistema?
10. É esperado que o sistema passe por futuros scales-up ou scales-out?
## Metas de Performance
1. Pontuação mínima de 90 no lighthouse
2. Tempo de resposta máxima do backend de um segundo
3. Vazão máxima do backend de mil usuários simultâneos
4. Suportar mil pesquisas e mil empréstimos simultâneos
5. Não há previsão nem intenção de scale-up ou scale-out do sistema
## Metas de Segurança
1. Recurso confidencial único: senha
2. Apenas o usuário precisa da senha para sua autenticação
3. Funciona 24/7
4. OWASP top 10
# Testes de Performance
Os testes de performance foram realizados com o [lighthouse](https://github.com/GoogleChrome/lighthouse).
Os resultados e problemas dos testes são abordados nas issues no final dessa página. Relatório completo em forma de HTML disponibilizado [nessa pasta zipada](https://www40.zippyshare.com/v/PODkyiHm/file.html).
## Tela Inicial
![home](https://i.imgur.com/C2GUGfJ.png)
## Tela de Login
![login](https://i.imgur.com/5GMcIW1.png)
## Tela de Menu do Bibliotecário
![bibliotecario](https://i.imgur.com/0eRVdMm.png)
## Tela de Menu do Usuário
![usuario](https://i.imgur.com/P44OEx3.png)
# Testes de Segurança
Os testes de segurança dessa aplicação tem como base os documentos da [OWASP-10](https://owasp.org/www-project-top-ten/). Dos 10 riscos abordados na documentação, 4 são abordados e verificados (Broken Authentication, Sensitive data exposure, Broken Access Control e Using componentes with known vulnerabilities).
## [Broken Authentication](https://owasp.org/www-project-top-ten/2017/A2_2017-Broken_Authentication)
As vulnerabilidades da tabela a seguir estão relacionadas a autenticação da aplicação.

|                            Vulnerabilidades                            | Encontrada na aplicação |                                                            Detalhes                                                            |                                                                                                         Solução                                                                                                          |
| :--------------------------------------------------------------------: | :---------------------: | :----------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|                          Credential Stuffing                           |           Sim           |                                   Tipo de ataque de força bruta, ler ataque de força bruta.                                    |                                                                                                Ler ataque de força bruta.                                                                                                |
|                         Ataque de força bruta                          |           Sim           |   No estado atual da aplicação, o invasor pode realizar esse tipo de ataque sem que nenhum mecanismo o detenha ou atrapalhe.   |                                                    Autenticação em múltiplos fatores, limitar o número de tentativas erradas, colocar delay entre tentativas erradas                                                     |
|                            Cadastros fracos                            |           Sim           | No estado atual da aplicação, o usuário poderá realizar um cadastro com um login e/ou password fraco, catalogado ou conhecido. | Implementar uma checagem de senhas fracas tendo no mínimo como base a [lista das 10000 piores senhas de acordo com a SecList](https://github.com/danielmiessler/SecLists/blob/master/Passwords/darkweb2017-top10000.txt) |
| Uso de dados puros, com criptografia fraca ou senhas com hashes fracos |           Não           |                       No estado atual da aplicação, é utilizado JWT e as senhas são armazenadas em hash.                       |                                                                                                      Sem problemas.                                                                                                      |
|             Falta ou falha na autenticação de dois fatores             |           Sim           |                          No estado atual da aplicação, não há uma autenticação em múltiplos fatores.                           |                                                                                    Implementar uma autenticação em múltiplos fatores                                                                                     |
|                    Exposição de ID da sessão em URL                    |           Não           |                                               A aplicação não usa IDs de sessão.                                               |                                                                                                      Sem problemas.                                                                                                      |
|           Não gerar uma nova sessão em um login bem sucedido           |           Sim           |                                No estado atual da aplicação, a aplicação não usa IDs de sessão.                                |                                                                                                      Sem problemas.                                                                                                      |
|                         Não invalidar a sessão                         |           Sim           |                                No estado atual da aplicação, a aplicação não usa IDs de sessão.                                |                                                                                                      Sem problemas.                                                                                                      |

## [Sensitive Data Exposure](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure)
As vulnerabilidades da tabela a seguir estão relacionadas a exposição de dados sensíveis na aplicação.

|                                          Vulnerabilidade                                           | Encontrada na Aplicação |                             Detalhes                             |                  Solução                   |
| :------------------------------------------------------------------------------------------------: | :---------------------: | :--------------------------------------------------------------: | :----------------------------------------: |
|                             Dados são transmitidos como texto simples                              |           Não           | No estado atual da aplicação, apenas a senha é um dado sensível. |               Sem problemas.               |
|                 Utilização de algum tipo de criptografia fraca ou antiga utilizada                 |           Não           |  No estado atual da aplicação, não há criptografias utilizadas.  |               Sem problemas.               |
| Utilização de chaves padrões, fracas ou reutilizadas e falta de gerenciamento ou rotação de chaves |           Sim           |          No estado atual da aplicação, a chave é fixa.           | Utilizar gerenciamento de chaves adequado. |

## [Broken Access Control](https://owasp.org/www-project-top-ten/2017/A5_2017-Broken_Access_Control)
As vulnerabilidades da tabela a seguir estão relacionadas ao controle de acesso da aplicação.

|                 Vulnerabilidade                  | Encontrada na Aplicação |                                       Detalhes                                        |                    Solução                     |
| :----------------------------------------------: | :---------------------: | :-----------------------------------------------------------------------------------: | :--------------------------------------------: |
| Ultrapassar controle de acesso modificando a URL |           Sim           | No estado atual da aplicação, podemos alterar a URL e entrar em uma página sem login. | Utilizar controle de acesso em rotas privadas. |
|      Permissão de mudança da chave primária      |           Não           |    No estado atual da aplicação, não há ID de sessão, apenas senha criptografada.     |                 Sem problemas.                 |
|              Elevação de privilégio              |           Não           |            No estado atual da aplicação, não há como elevar o privilégio.             |                 Sem problemas.                 |
|             Manipulação de metadata              |           Não           |               No estado atual da aplicação, sem problemas de metadata.                |                 Sem problemas.                 |
|           Configuração errada do CORS            |           Não           |         No estado atual da aplicação, o CORS está configurado com whitelist.          |                 Sem problemas.                 |
|      Navegar em rotas de privilégio elevado      |           Não           |           No estado atual da aplicação, há somente um nível de privilégio.            |                 Sem problemas.                 |
|       Acesso da API sem acesso de controle       |           Não           |            No estado atual da aplicação, há controle de acesso no backend.            |                 Sem problemas.                 |

## [Using Components with Known Vulnerabilities](https://owasp.org/www-project-top-ten/2017/A9_2017-Using_Components_with_Known_Vulnerabilities)
As vulnerabilidades das tabelas a seguir estão relacionadas a utilização de terceiros com vulnerabilidades conhecidas.

|                                          Vulnerabilidade                                          | Encontrada na Aplicação |                                                         Detalhes                                                          |                        Solução                        |
| :-----------------------------------------------------------------------------------------------: | :---------------------: | :-----------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------: |
|                            Desconhecimento das dependências do projeto                            |           Não           |                        O package-lock e yarn-lock do projeto disponibiliza todas essas informações                        |                      Resolvido.                       |
|                  Dependências desatualizadas, não suportadas e/ou descontinuadas                  |           Sim           |                                         Informações detalhadas na tabela abaixo.                                          | Atualizar ou não utilizar dependências problemáticas. |
|                       Não escaneamento e monitoramento de vulnerabilidades                        |           Não           |                                    A equipe de arquitetura está fazendo esse trabalho.                                    |                      Resolvido.                       |
|             Não manutenção e atualização em intervalos para resolver/verificar riscos             |           Não           |                                A aplicação ainda está em fase de desenvolvimento e testes.                                |                      Resolvido.                       |
| Desenvolvedores não verificam a compatibilidade de todos os componentes e bibliotecas modificadas |           Sim           | A equipe de desenvolvedores é pequena, isso impossibilita a checagem e monitoramento de todas as dependências do projeto. |               Aumentar a equipe de PSW.               |
# Sugestões
Para finalizar o relatório, segue algumas sugestões finais em forma de issues.
## Issues de Segurança
1. [Issue-02](https://github.com/dsm-cefet-rj/trabalho-integrado-20202-ciano/issues/2)
2. [Issue-03](https://github.com/dsm-cefet-rj/trabalho-integrado-20202-ciano/issues/3)
3. [Issue-04](https://github.com/dsm-cefet-rj/trabalho-integrado-20202-ciano/issues/4)
4. [Issue-05](https://github.com/dsm-cefet-rj/trabalho-integrado-20202-ciano/issues/5)
5. [Issue-06](https://github.com/dsm-cefet-rj/trabalho-integrado-20202-ciano/issues/6)
6. [Issue-07](https://github.com/dsm-cefet-rj/trabalho-integrado-20202-ciano/issues/7)
## Issues de Performance
1. [Issue-01](https://github.com/dsm-cefet-rj/trabalho-integrado-20202-ciano/issues/1)
## Issues de Arquitetura
1. [Issue-08](https://github.com/dsm-cefet-rj/trabalho-integrado-20202-ciano/issues/8)
2. [Issue-09](https://github.com/dsm-cefet-rj/trabalho-integrado-20202-ciano/issues/9)
3. [Issue-10](https://github.com/dsm-cefet-rj/trabalho-integrado-20202-ciano/issues/10)
4. [Issue-11](https://github.com/dsm-cefet-rj/trabalho-integrado-20202-ciano/issues/11)
# Lista de verificação
## Captura de Requisitos
- Você identificou metas de desempenho em um nivel alto com as partes interessadas?
  - [Metas de Performance](#metas-de-performance)
  - [Testes de Performance](#testes-de-performance)
- Você considerou as metas de tempo de resposta e vazão?
  - [Metas de Performance](#metas-de-performance)
- Faça suas metas distinguir entre o desempenho observado e o real?
  - As metas foram separadas em testes no lighthouse (observado) e testes futuros no jmeter (real)
- Você avaliou as suas metas de desempenho quanto à razoabilidade?
  - No primeiro momento, foi feita uma reunião com o grupo de PSW para estabelecer as metas, porém falta a implementação das metas em código para uma conclusão final.
- Você definiu as expectativas das partes interessadas sobre oque é viável em sua arquitetura?
  - A partir da reunião conseguimos traçar um bom plano para o primeiro relatório de segurança e performance. Após o início das implementações das sugestões saberemos definitivamente se todas as sugestões e expectativas são viáveis.
- Você definiu metas de desempenho no contexto de uma carga expecífica no sistema?
  - Sim, há duas funcionalidades essenciais (solicitação de empréstimo e pesquisa de livros). Ambas deverão suportar um máximo de 1000 chamadas simultâneas em no máximo 2 segundos.
## Definição de Arquitetura
- Você identificou os principais problemas de desempenho em potencial em sua arquitetura?
  - [Issues de Performance](#issues-de-performance)
- Você sabe qual carga de trabalho o seu sistema pode processar? Você priorizou diferentes classes de trabalho?
  - Há apenas uma estimativa viável da carga de trabalho do sistema, mas não foram realizados testes de carga para uma resposta definitiva.
- Você identificou e validou as suposições feitas em relação ao desempenho?
  - [Metas de Performance](#metas-de-performance)
  - [Issues de Performance](#issues-de-performance)
- Você já procurou oportunidades para relaxar a consistência transacional, especialmente se você está planejando um sistema distribuído ou em grande escala?
  - Para o backend desse sistema, será utilizado o mongodb, um [NoSQL DataBase](https://www.mongodb.com/nosql-explained). Sendo assim não foi feita a procura por tais oportunidades, até mesmo devido que não há planejamento para expansão do sistema.
- Você revisou sua arquitetura para armadilhas comuns de desempenho?
  - Segundo ao livro [Software Systems Architeture](https://www.amazon.com/Software-Systems-Architecture-Stakeholders-Perspectives-dp-0133987868/dp/0133987868/), Parte IV: The Perspective Catalog, Capítulo 25: The Performance and Scalability Perspective, páginas 420 à 425, foram revisadas as seguintes armadilhas:
    - Imprecise Performance and Scalability Goals
      - Metas aprovadas pelos stakeholders
      - Não estou satisfeito com as metas de performance, apenas com as de segurança
      - Metas foram comunicadas aos demais integrantes do time
      - Critérios de aceitação foram todos baseados em metas estabelicidas com os stakeholders
    - Unrealistic Models
      - Não foram realizados testes suficientes
      - Não foram realizados testes paralelos
      - Não foram comparados os resultados do modelo com os testes
    - Use of Simple Measures for Complex Cases
      - Não foram questionadas as validades das análises feitas pois ainda não foram realizados testes pós implementações
      - Não foram consideradas as diferenças do ambiente de teste e do ambiente de desenvolvimento, pois está fora do escopo inicial
    - Inappropriate Partitioning
      - Através de revisões detalhadas do código fonte, não foram encontradas partições inapropriadas, muito pelo contrário, o sistema deve ser mais particionado
    - Invalid Environment and Platform Assumptions
      - Metas e Premissas foram devidamente avaliadas e discutidas e ambas continuarão a ser avaliadas como parte da análise de performance
      - Não foram identificadas estratégias de mitigação em caso de Premissas e Metas erradas
    - Too Much Indirection
      - Através de revisões detalhadas do código fonte, não foram encontradas demasiadas indireções
      - Pelo motivo listado acima não se faz necessário uma análise comparativa entre as vantagens funcionais e desvantagens de performance
    - Concurrency-Related Contention
      - O elemento do sistema que deve lidar com grandes quantidades de processamento paralelo é o Banco de Dados. E, através de uma inspeção dele foi concluído que todas o processamento é feito em paralelo através do bloqueio de granuralidade múltipla
      - Não foram feitas as implepentações
      - Não foram feitos os testes comportamentais de elementos críticos concorrentes
    - Careless Allocation of Resources
      - Através de revisões do código, foi constatada que não há preocupações em relação a alocação de memória
      - Através de revisões do código, foi constatado grande maioria dos recursos foram alocados na inicialização
      - Através de revisões do código, foi constatado que alguns recursos podem ser usados de maneira menos custosa
      - Foi feita uma reunião com um dos desenvolvedores de software para explicar as boas práticas
    - Disregard for Network and In-Process Invocation Differences
      - Não será utilizado nenhum tipo de cloud computing
      - Não há invocações de elementos no sistema em máquinas diferentes
## Checklist de Segurança
- Você identificou os recursos confidenciais contidos no sistema?
  - Através da reunião foi constatado que apenas a senha é confidencial
- Você identificou os conjuntos de identidades (principais) que precisam de acesso aos recursos?
  - Apenas as entidades Users precisará desse recurso
- Você identificou as necessidades de disponibilidade do sistema?
  - O sistema precisará ficar disponível 24/7
- Existe uma política de segurança, incluindo controle de acesso e necessidades de integridade de informação?
  - Existe, senhas são criptografadas com hash e rotas são privadas através do controle de acesso
- A política de segurança é o mais simples possível?
  - É simples de forma a ter uma segurança mínima, mas é recomendável um 2FA
- Você trabalhou um modelo de ameaça formal para identificar os riscos de segurança?
  - Sim, eles foram trabalhados detalhadamente na seção: [Testes de Segurança](#testes-de-segurança)
- Você revisou seus requisitos de segurança com especialistas externos?
  - Não, porém os modelos de segurança foram retirados da [OWASP Top Ten](https://owasp.org/www-project-top-ten/)
- Você abordou cada ameaça identificada no modelo de ameaça de maneira nescessária?
  - Cada abordagem foi baseada na OWASP e na reunião realizada
- Você usou o máximo possível de tecnologia de segurança de terceiros?
  - Foi utilizado para a segurança, express com passport e JWT. Todas são tecnologias de terceiro open-source, usadas e válidadas em diversos projetos em produção
- Você produziu um design geral integrado para a solução de segurança?
  - No design atual de segurança, a autenticação e senha são mantidos através de diferentes componentes do sistema através da redux store, logo ele é integrado
- Você considerou todos os princípios de segurança padrão ao projetar a infraestrutura?
  - Todos os princípios foram devidamente considerados tendo sempre como base a OWASP
- A sua infraestrutura de segurança é o mais simples possível?
  - Sim, ela atende quase todos os requisitos mínimos da OWASP
- Você definiu como identificar e se recuperar de violações de segurança?
  - Não, atualmente não há nenhuma política para recuperação em caso de violações de segurança
- Você aplicou os resultados da perspectiva de segurança a todas as visualizações afetadas?
  - Não, até o momento da criação desse relatório nenhuma implementação foi realizada
- Os especialistas externos revisaram seu projeto de segurança?
  - Não, apesar de usar vários elementos válidados por especialistas, nenhuma análise foi feita por um especialista externo