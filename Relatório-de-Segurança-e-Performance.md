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
3. Vazão mínima do backend de mil usuários simultâneos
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