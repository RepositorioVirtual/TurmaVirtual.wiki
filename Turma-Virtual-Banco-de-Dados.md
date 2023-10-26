![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/Banco_de_dados.jpg?raw=true)
![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/bancdados.gif?raw=true)

> O que é um Banco de Dados? 

Bancos de dados ou bases de dados são conjuntos de arquivos relacionados entre si, podendo conter registros sobre pessoas, lugares ou informações em geral. São coleções organizadas de informações, geralmente armazenada em formato eletrônico, que permite a recuperação, gerenciamento e análise eficientes de dados. Esses dados podem ser de natureza variada, como textos, números, imagens, vídeos, sistemas de gerenciamento de informações pessoais até grandes sistemas de processamento de transações em empresas. 

Os dados são geralmente organizados em tabelas, que consistem em linhas (registros) e colunas (campos). Cada linha representa uma entrada de dados individual e cada coluna contém um tipo específico de informação. 

Cada Banco é projetado para atender a necessidades específicas. Alguns exemplos incluem o bancos de dados relacionais (RDBMS) que armazena os dados em tabelas relacionadas (MySQL, Oracle e PostgreSQL), o banco de dados (NoSQL) projetado para lidar com tipos de dados não estruturados ou semiestruturados (MongoDB e Cassandra), tempos também os bancos de dados em memória que armazena os dados na memória principal, permitindo um acesso mais rápido (Redis e Memcached), os bancos de dados de gráficos que são projetados para armazenar e consultar dados de forma eficiente em estruturas de grafo (Neo4j), e o banco de dados de séries temporais especializados em armazenar e consultar dados de séries temporais, como registros de sensores e métricas de desempenho (InfluxDB). 

Os bancos desempenham um papel essencial em sistemas de informação modernos, permitindo que as organizações armazenem e utilizem eficazmente grandes quantidades de dados para tomar decisões, automatizar processos e oferecer suporte a aplicativos de software.

## Onde surgiu? ## 

O banco de dados assim como muitos conceitos na vida surgiu de um problema, e esse problema foi chamado de (REDUNDÂNCIA DE DADOS). 

Essa redundância de dados ocorre quando uma determinada informação está representada no sistema de um computador várias vezes. Existem dois tipos de redundância, sendo uma delas a (redundância controlada de dados) e a (redundância não controlada de dados).

A redundância controlada de dados acontece quando o software tem conhecimento da múltipla representação da informação e garante a sincronia entre as diversas representações, dessa forma, a redundância é utilizada para melhorar a confiabilidade ou o desempenho global do sistema. Um exemplo é um sistema distribuído, onde uma mesma informação é armazenada em vários computadores, permitindo acesso rápido a partir de qualquer um deles.

Já a redundância (não controlada) de dados acontece quando a responsabilidade pela manutenção da sincronia entre as diversas representações de uma informação está com o usuário e não com o software. Esse tipo de redundância inclusive deve ser evitado, pois traz consigo vários tipos de problemas como a mesma informação entrando várias vezes no sistema do computador exigindo um processamento e trabalho desnecessário, ou então, inconsistências de dados por erros do próprio usuário modificando a informação. 

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img1.png?raw=true)

Para Solucionar os problemas causados pelas redundâncias nas informações, foi criado o compartilhamento de dados, dessa forma cada informação é armazenada uma única vez, sendo acessada pelos vários sistemas que dela necessitam, e isso é claro tem um reflexo na estrutura do software e nas estruturas internas dos arquivos que passa a ser mais complexos, pois eles devem ser construídos de forma a atender às necessidades de diferentes partes dos sistemas. Para contornar este problema, usa-se um sistema de gerência de banco de dados (SGBD).

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img2.png?raw=true)

A programação de aplicações em computadores sofreu profundas modificações desde seus primórdios, as operações da interface dos usuários, as transformações de dados e cálculos, as operações de armazenamento de dados, bem como as tarefas de comunicação com outros sistemas e programas. No início, usava-se linguagens como COBOL, Basic, C e outras, e os programadores incorporavam em um único programa toda funcionalidade desejada, hoje, a grande maioria dos programas comunica-se com os usuários através de interfaces gráficas de janelas.

## Para que Serve um Banco de Dados? ##

Um banco de dados serve, para que todas as informações possam ser registradas e armazenadas de maneira SEGURA, ORGANIZADA e PADRONIZADA.

Imagine que, há não muitos anos, um consultório médico possuía todos os seus registros de pacientes armazenados em uma imensa sala repleta de papéis e formulários guardados em arquivos.

Conforme o número de pacientes e dados a serem armazenados crescia, até mesmo a administração destes dados em um computador tornou-se problemática, uma vez que manipular e/ou alterar estes arquivos dava cada vez mais trabalho.
Com o advento dos computadores, todos estes registros foram digitalizados e armazenados em um HD, seja em formato de planilhas do excel ou registros de imagem.

## Introdução, Nascimento Linguagem (SQL) ##


Em meados da década de 1970, no mesmo mês em que a seleção brasileira de futebol se sagrava tricampeã na copa do México em junho, a “Association of Computer Machinery” (ACM), publicava um novo artigo sobre (Um Modelo Relacional de Dados para Grandes Bancos de Dados Compartilhados), de autoria do matemático e pesquisador da IBM, Edgar Frank Codd. 

Logo depois Donald D. Chamberlin e Raymond F. Boyce, pesquisadores no IBM de San Jose, apresentam uma linguagem baseada na álgebra relacional usada como fundamento no artigo de Edgar Codd denominada SEQUEL “Structured English Query Language” (em tradução livre: "Linguagem de consulta estruturada em inglês”) mas que algum tempo depois foi alterado simplesmente para SQL “Structured Query Language” (Linguagem de consulta estruturada). 

logo após isso, outras empresas passaram a implementar soluções através desses sistemas que vieram a ser conhecidos em português como: "Sistemas de Gerenciamento de Banco de Dados Relacionais" (SGBDR). Em 1979, ou seja, quase 10 anos depois daquele artigo publicado pela (ACM) a Relational Software (atualmente Oracle) apresentou ao mercado o primeiro produto comercial com base na linguagem SQL, o Oracle V2 para computadores (VAX). A partir da década de 1980, outras empresas passaram a desenvolver seus próprios sistemas de bancos de dados relacionais com base na SQL, por isso tornou-se necessário "padronizar" a linguagem.

## Entidade-Relacionamento ##

A entidade-relacionamento, também conhecida como (ER), foi criada em 1976 por Peter Chen, sendo logo considerada como padrão para modelagem conceitual. A entidade se designa como um “conjunto de objetos da realidade modelada sobre os quais deseja-se manter informações no banco de dados.”, considerando é claro, somente os objetos sobre os quais se deseja manter as informações. 

- ![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img3.png?raw=true)

- ![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img4.png?raw=true)

Diagramas ER são mais utilizados para projetar ou depurar bancos de dados relacionais nas áreas de engenharia de software, sistemas de informações empresariais, educação e pesquisa, pois eles estão relacionados com diagramas de estrutura de dados (DEDs), que incidem sobre as relações de elementos dentro de entidades em vez de relações entre as próprias entidades. 

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img5.png?raw=true)

Os DERs, usam um conjunto definido de símbolos, tais como retângulos, diamantes, ovais e linhas de conexão para representar a interconectividade de entidades, relacionamentos e seus atributos, já que eles espelham estruturas gramaticais, onde entidades são substantivos e relacionamentos são verbos.


![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img6.png?raw=true)


### Entidade

Uma entidade é algo que pode ser definido, e ter dados armazenados sobre ele como uma pessoa, um objeto, conceito ou evento. Pense em entidades como substantivos, assim como um cliente, estudante, carro ou produto.

Entidades são categorizadas como forte, fraca ou associativa. Uma entidade forte pode ser definida unicamente pelos seus próprios atributos, enquanto uma entidade fraca não pode. Uma entidade associativa junta entidades (ou elementos) dentro de um conjunto de entidades. 

### Relacionamento

Como entidades atuam umas sobre as outras ou estão associadas uma com a outra. Pense em relacionamentos como verbos. Um estudante por exemplo, pode se inscrever em um curso, as duas entidades aqui seriam o aluno e o curso, e o relacionamento descrito é o ato de matricular-se, assim conectando as duas entidades. Relacionamentos são tipicamente representados por diamantes ou etiquetas diretamente sobre as linhas de ligação. No relacionamento recursivo por exemplo, a mesma entidade participa mais de uma vez na relação.

> Símbolos e Notações De Diagramas (ER)


ESTILO NOTAÇÃO CHEN:
- ![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img7.png?raw=true)

- ![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img8.png?raw=true)

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img9.png?raw=true)

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img10.png?raw=true)


![]( https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img11.png?raw=true)



## Álgebra Relacional

A álgebra relacional é um conjunto de operações matemáticas que é utilizada para manipular e consultar dados armazenados em um banco de dados relacional. Ela fornece uma linguagem formal para descrever operações de consulta e transformações sobre tabelas (relações) em um banco de dados.

Ela opera em relações que são conjuntos de tuplas (linhas) com atributos (colunas), essas operações na álgebra relacional são operações de conjunto, onde os resultados também são relações.

### Aqui Estão Algumas Operações Fundamentais Da Álgebra Relacional:

A seleção (σ) (letra grega sigma), é uma operação para um conjunto inicial fornecido como argumento, que produz um subconjunto estruturalmente idêntico, mas apenas com os elementos do conjunto original que atendem a uma determinada condição (chamada de predicado). A seleção pode ser entendida como uma operação que filtra as linhas de uma relação (tabela), e é uma operação unária, pois opera sobre um único conjunto de dados.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img12.png?raw=true)

A Projeção é indicada pela letra grega (pi (π)), que produz um conjunto onde há um elemento para cada elemento do conjunto de entrada, sendo que a estrutura dos membros do conjunto resultante é definida nos argumentos da operação, podendo ser entendida como uma operação que filtra as colunas de uma tabela. Por operar sobre apenas um conjunto de entrada é classificada como uma operação unária.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img13.png?raw=true)

A união produz como resultado uma relação que contém todas as linhas da primeira relação seguidas de todas as linhas da segunda tabela. A Relação resultante possui a mesma quantidade de colunas que as relações originais, e tem um número de linhas que é no máximo igual à soma das linhas das relações fornecidas como operandos, já que as linhas que são comuns a ambas as relações aparecem uma única vez no resultado.

União (∪): Combina duas relações com o mesmo esquema, mantendo apenas tuplas distintas.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img14.png?raw=true)

A interseção é uma operação adicional que produz como resultado uma tabela que contém, sem repetições, todos os elementos que são comuns às duas tabelas fornecidas como operandos. As tabelas devem ser união-compatíveis.

Interseção (∩): Retorna tuplas que estão presentes em ambas as relações

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img15.png?raw=true)

A diferença é uma operação que requer como operandos duas relações união-compatíveis, ou seja, estruturalmente idênticas. O resultado é uma relação que possui todas as linhas que existem na primeira relação e não existem na segunda.
Diferença (−): Retorna tuplas presentes em uma relação, mas não na outra.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img16.png?raw=true)

O resultado do produto cartesiano de duas relações é uma terceira relação contendo todas as combinações possíveis entre os elementos das relações originais.

Essa relação resultante possuirá um número de colunas que é igual à soma das quantidades de colunas das duas relações iniciais, e um número de linhas igual ao produto do número de suas linhas. 

Portanto, se fizermos o produto cartesiano de uma relação (A) que possua 5 colunas e 10 linhas com uma relação (B) onde existem 3 colunas e 8 linhas, a relação resultante terá 5+3= 8 colunas e 10*8= 80 linhas.

Produto Cartesiano (×): Combina todas as tuplas de uma relação com todas as tuplas de outra relação.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img17.png?raw=true)

O resultado da operação junção natural é uma relação com todas as combinações das tuplas na relação1 (R1) e relação2 (R2) nas quais os seus atributos em comum são iguais.

É uma operação que produz uma combinação entre as linhas de uma relação com as linhas correspondentes de outra relação, sendo em princípio correspondente a uma seleção pelos atributos de relacionamento sobre um produto cartesiano dessas relações:

A operação de junção foi criada porque esse tipo de combinação de tabelas é muito comum, facilitando com isso a escrita de expressões. A tabela resultante de uma junção tem todas as colunas da primeira tabela e todas da segunda tabela.

Junção (⨝): Combina tuplas de duas relações com base em uma condição específica.

![]( https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/ban_img18.png?raw=true)

Essas operações podem ser combinadas para formar consultas complexas e expressar uma variedade de operações de manipulação e consulta de dados em bancos de dados relacionais. A álgebra relacional serve como a base para a linguagem SQL, que é amplamente usada para consultar e manipular bancos de dados relacionais.

A normalização de banco de dados é um processo essencial no design de sistemas de gerenciamento de banco de dados (SGBD) para garantir a eficiência, a integridade e a consistência dos dados armazenados. Ela envolve a organização de dados em tabelas e a aplicação de regras específicas para minimizar a redundância e evitar anomalias de atualização, exclusão e inserção.

### Os principais objetivos da normalização são:

Eliminar a redundância de dados: Evitar a repetição desnecessária de informações, o que economiza espaço e reduz a possibilidade de inconsistências;

Evitar anomalias de atualização, exclusão e inserção: Garantir que as operações de atualização, exclusão e inserção de dados não causem problemas inesperados, como a perda de informações;

Manter a consistência dos dados: Certificar-se de que os dados estão consistentes em todo o banco de dados, o que é fundamental para a precisão das informações;

A normalização é geralmente dividida em várias formas normais (1NF, 2NF, 3NF, BCNF, 4NF, 5NF etc.), cada uma com regras específicas para garantir a organização adequada dos dados;

Primeira Forma Normal (1NF):
Cada coluna em uma tabela deve conter apenas valores atômicos (indivisíveis).
Todas as entradas em uma coluna devem ser do mesmo tipo.

Segunda Forma Normal (2NF):
Atende aos requisitos da 1NF.
Todos os atributos não chave estão totalmente dependentes da chave primária.

Terceira Forma Normal (3NF):
Atende aos requisitos da 2NF.

A eliminação de qualquer coluna não chave não deve causar a perda de informações sobre outras colunas não chave;

A normalização pode ser estendida para formas normais superiores (por exemplo, a BCNF) dependendo da complexidade e das necessidades do banco de dados;

É importante equilibrar a normalização para evitar a complexidade excessiva e garantir um desempenho adequado do banco de dados, pois a normalização excessiva pode levar a muitas junções (joins), o que pode impactar a performance em consultas. Portanto, o projeto do banco de dados deve levar em consideração os requisitos específicos do sistema em termos de desempenho, escalabilidade e flexibilidade.


