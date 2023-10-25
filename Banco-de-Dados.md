# Turma Virtual de Banco de Dados 

## O que é um Banco de Dados? ##

Bancos de dados ou bases de dados são conjuntos de arquivos relacionados entre si, podendo conter registros sobre pessoas, lugares ou informações em geral. São coleções organizadas de informações, geralmente armazenada em formato eletrônico, que permite a recuperação, gerenciamento e análise eficientes de dados. Esses dados podem ser de natureza variada, como textos, números, imagens, vídeos, sistemas de gerenciamento de informações pessoais até grandes sistemas de processamento de transações em empresas. 

Os dados são geralmente organizados em tabelas, que consistem em linhas (registros) e colunas (campos). Cada linha representa uma entrada de dados individual e cada coluna contém um tipo específico de informação. 

Cada Banco é projetado para atender a necessidades específicas. Alguns exemplos incluem o bancos de dados relacionais (RDBMS) que armazena os dados em tabelas relacionadas (MySQL, Oracle e PostgreSQL), o banco de dados (NoSQL) projetado para lidar com tipos de dados não estruturados ou semiestruturados (MongoDB e Cassandra), tempos também os bancos de dados em memória que armazena os dados na memória principal, permitindo um acesso mais rápido (Redis e Memcached), os bancos de dados de gráficos que são projetados para armazenar e consultar dados de forma eficiente em estruturas de grafo (Neo4j), e o banco de dados de séries temporais especializados em armazenar e consultar dados de séries temporais, como registros de sensores e métricas de desempenho (InfluxDB). 

Os bancos desempenham um papel essencial em sistemas de informação modernos, permitindo que as organizações armazenem e utilizem eficazmente grandes quantidades de dados para tomar decisões, automatizar processos e oferecer suporte a aplicativos de software.

## Onde surgiu? ## 

O banco de dados assim como muitos conceitos na vida surgiu de um problema, e esse problema foi chamado de (REDUNDÂNCIA DE DADOS). 

Essa redundância de dados ocorre quando uma determinada informação está representada no sistema de um computador várias vezes. Existem dois tipos de redundância, sendo uma delas a (redundância controlada de dados) e a (redundância não controlada de dados).

A redundância controlada de dados acontece quando o software tem conhecimento da múltipla representação da informação e garante a sincronia entre as diversas representações, dessa forma, a redundância é utilizada para melhorar a confiabilidade ou o desempenho global do sistema. Um exemplo é um sistema distribuído, onde uma mesma informação é armazenada em vários computadores, permitindo acesso rápido a partir de qualquer um deles.

Já a redundância (não controlada) de dados acontece quando a responsabilidade pela manutenção da sincronia entre as diversas representações de uma informação está com o usuário e não com o software. Esse tipo de redundância inclusive deve ser evitado, pois traz consigo vários tipos de problemas como a mesma informação entrando várias vezes no sistema do computador exigindo um processamento e trabalho desnecessário, ou então, inconsistências de dados por erros do próprio usuário modificando a informação. 

! [] ()

Para Solucionar os problemas causados pelas redundâncias nas informações, foi criado o compartilhamento de dados, dessa forma cada informação é armazenada uma única vez, sendo acessada pelos vários sistemas que dela necessitam, e isso é claro tem um reflexo na estrutura do software e nas estruturas internas dos arquivos que passa a ser mais complexos, pois eles devem ser construídos de forma a atender às necessidades de diferentes partes dos sistemas. Para contornar este problema, usa-se um sistema de gerência de banco de dados (SGBD).

! [] ()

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



