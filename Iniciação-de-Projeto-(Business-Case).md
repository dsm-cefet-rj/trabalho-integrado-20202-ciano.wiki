# Nome/Propósito
Biblioteca Universitária- O sistema tem como objetivo facilitar e automatizar o processo de negócio de bibliotecas presentes em universidades. Além disso, tem como propósito automatizar e amparar o trabalho do bibliotecário no processo de controle, de cadastramento, de perdas e de empréstimos de livros.

# Business Case
O contexto onde o sistema está envolvido é o de Instituições Universitárias nas quais existe uma demanda crescente por empréstimos,  reservas e renovações de livros por parte dos alunos e dos professores. Muitas dessas bibliotecas dispõem de milhares de exemplares e muitas das vezes sistemas de gestão de acervo tecnicamente obsoletos ou manuais. Nesse cenário de negócio, encontramos dificuldades e desperdícios reais na utilização dessas ferramentas, visto que o controle é crucial para que não ocorra perda de livros, principais geradores de valor para o negócio. Ainda, é necessário processar diversos outros indicadores e relatórios para o funcionamento do negócio, como: saber se os livros requeridos pelos alunos e professores possuem exemplares disponíveis, quais livros a biblioteca precisa adquirir e saber a quantidade de livros disponíveis na biblioteca de cada exemplar. Nesse contexto, o objetivo principal da Biblioteca Universitária é automatizar e controlar a quantidade, a demanda, as perdas, as devoluções e as solicitações de empréstimos e as renovações de livros que ocorrem, naturalmente, em uma biblioteca.

# Processo de negócio Principal
O aluno/professor solicita o empréstimo de livros. Então eles vão para biblioteca e fazem uma consulta no sistema para verificar se tem o livro na biblioteca. Se por acaso não tiver o livro aparecerá automaticamente um botão que tem como objetivo que aluno/professor solicite que a biblioteca adquira este livro não disponível no seu acervo. Já no caso se tiver o livro aparecerá na tela código de localização do livro dentro da biblioteca. Então o aluno/professor vai se dirigir ao bibliotecário com o(s) livro(s). O bibliotecário pedirá ao aluno/professor a sua matrícula. Se por acaso o aluno não estiver cadastrado na biblioteca então o bibliotecário deverá primeiramente fazer o cadastramento do aluno/professor no sistema. Senão o sistema vai verificar se o aluno está multado ou se o número de livros solicitado pelo aluno/professor seja menor do que a quantidade máxima de livros que pode ser emprestado. Caso o aluno/professor seja multado ou se o número de livros solicitado pelo aluno/professor seja maior a quantidade máxima de livros que pode ser emprestado então o sistema cancela o pedido de empréstimo do livro. Senão aparecerá no sistema uma mensagem mostrando que o empréstimo do livro foi realizado com sucesso.

# Valor Presente Líquido
## Receita
A receita do projeto é proveniente da redução de custos da biblioteca principalmente com perdas no acervo e com a economia de papel nos processos principais (empréstimos de livros, emissão de comprovantes, etc.). Nos primeiros quatro meses não prospectamos redução, por se tratar do desenvolvimento do projeto. A partir do 4 mês, planejamos um crescimento progressivo na redução dos custos.
Calculando a redução de custos mensal média no período de R$725,00 no final dos 24 meses, o projeto teria payback em cerca de mais 50 meses. 
## Despesa
Para o cálculo da despesa, consideramos um valor de R$1500 reais relativos à infraestrutura da aplicação (contratação de serviços de hospedagem e cloud). A mão de obra, para fins de corte de custos, será da própria universidade, através de uma parceria com os cursos da área de TI, sendo disponibilizadas quatro bolsas de iniciação científica para desenvolvedores no valor de R$500,00, totalizando R$2000,00 de mão de obra. No total estimamos R$3500,00 de custos com despesas nos primeiros 7 meses de construção e suporte inicial da aplicação. Depois desse prazo, estimamos somente o custo com infraestrutura. 

## Tabela Financeira
*Mês|Receita|VF Receita|Despesa|VF Despesa*
:-----:|:-----:|:-----:|:-----:|:-----:
0|R$0.00|R$0.00|R$3,500.00|R$3,500.00
1|R$0.00|R$0.00|R$3,500.00|R$3,570.00
2|R$0.00|R$0.00|R$3,500.00|R$3,641.40
3|R$0.00|R$0.00|R$3,500.00|R$3,714.23
4|R$300.00|R$324.73|R$3,500.00|R$3,788.51
5|R$360.00|R$397.47|R$3,500.00|R$3,864.28
6|R$420.00|R$472.99|R$3,500.00|R$3,941.57
7|R$480.00|R$551.37|R$1,500.00|R$1,723.03
8|R$540.00|R$632.70|R$1,500.00|R$1,757.49
9|R$600.00|R$717.06|R$1,500.00|R$1,792.64
10|R$660.00|R$804.54|R$1,500.00|R$1,828.49
11|R$720.00|R$895.23|R$1,500.00|R$1,865.06
12|R$780.00|R$989.23|R$1,500.00|R$1,902.36
13|R$840.00|R$1,086.63|R$1,500.00|R$1,940.41
14|R$900.00|R$1,187.53|R$1,500.00|R$1,979.22
15|R$960.00|R$1,292.03|R$1,500.00|R$2,018.80
16|R$1,020.00|R$1,400.24|R$1,500.00|R$2,059.18
17|R$1,080.00|R$1,512.26|R$1,500.00|R$2,100.36
18|R$1,140.00|R$1,628.20|R$1,500.00|R$2,142.37
19|R$1,200.00|R$1,748.17|R$1,500.00|R$2,185.22
20|R$1,260.00|R$1,872.29|R$1,500.00|R$2,228.92
21|R$1,320.00|R$2,000.68|R$1,500.00|R$2,273.50
22|R$1,380.00|R$2,133.45|R$1,500.00|R$2,318.97
23|R$1,440.00|R$2,270.73|R$1,500.00|R$2,365.35
TOTAL| |R$23,917.53| |R$60,501.36

Redução de custos média no período|VPL|IBC|Payback em meses
:-----:|:-----:|:-----:|:-----:
R$725.00|-R$36,583.83|0.40|50

# Benefícios
## Benefícios Diretos
O projeto proposto visa implementar uma estrutura que viabilize diversas melhorias nos processos principais referentes à biblioteca universitária. Dentre elas destacamos:

### A diminuição do tempo gasto com empréstimos, reservas e renovações.
Hoje, é gasto muito tempo com processos manuais de registro das transações envolvendo os livros. A solução traria mais segurança, confiabilidade nos dados e eficiência para a realização dessas atividades.
### A redução do índice de perda de livros. 
Os livros, principal elemento no processo de negócio do cliente, necessitam ser mantidos em bom estado e sob o radar da biblioteca. O software a ser implementado possibilitaria esse rastreamento, além de gerar dados que podem ser utilizados como base para a extração de informações, como: a quantidade de livros emprestada por período, frequência média de empréstimos por aluno, entre outros indicadores que possam ser úteis para a instituição de ensino.

## Benefícios Indiretos
### A implementação fornece maior amparo aos estudantes de baixa renda.
Existe uma grande parcela de estudantes na universidade hoje que possuem limitações financeiras, tanto para a compra de materiais didáticos, quanto para o próprio deslocamento até a instituição. Com a implementação da ferramenta, o acesso aos dados do acervo que antes seria somente presencialmente passa a ser distribuído. Nesse cenário um estudante conseguiria procurar a disponibilidade de um exemplar, consultar datas e prazos sobre seus empréstimos ou sua situação no sistema direto do seu celular, economizando assim o tempo e o dinheiro necessários para os mesmos processos de maneira presencial.
### Aumento da segurança para os funcionários da biblioteca na pandemia ou situações de emergência.
No cenário pandêmico atual, a implementação desse tipo de plataforma se mostra extremamente útil para o controle sanitário da biblioteca. Automatizando e virtualizando a maioria dos processos envolvendo o contato com os alunos, diminui-se o número de pessoas na biblioteca por dia, naturalmente diminuindo as chances de transmissão de doenças infecciosas.

# Riscos
### Mercado saturado.
O mercado no qual o software se encontra já é bastante saturado de soluções ERP que podem suprir as necessidades da biblioteca.
### Falta de recursos para implantação
Por se tratar do contexto universitário, pode-se encontrar problemas com relação a verba para implementação e manutenção do sistema. Existem situações como o sucateamento das universidades públicas, e a inadimplência de alunos em diversas instituições privadas que podem trazer riscos às finanças da instituição, comprometendo o financiamento do projeto.
