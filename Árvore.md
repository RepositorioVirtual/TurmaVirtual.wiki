![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/estr_arvo02.png?raw=true)

Imagine uma árvore genealógica com relacionamentos de todas as gerações: 

* Avós, 
* Pais, 
* Filhos, 
* Irmãos e assim por diante. 

Geralmente organizado de modo hierárquico.

# Uma Árvore ou um Galho?

Uma árvore é uma estrutura de dados não linear que representa dados de forma hierárquica. Ela é composta por um conjunto de entidades chamadas nós, que são conectados por arestas. Cada nó contém um valor ou dados e pode ou não ter um nó filho. 

O primeiro nó da árvore é chamado de raiz, se este nó raiz é conectado por outro nó, a raiz é então um nó pai e o nó conectado é um nó filho, e as ligações são chamadas de arestas, sendo amplamente utilizadas em ciência da computação e especialmente em algoritmos de busca e classificação. Elas são eficientes e simples em relação ao tratamento computacional, diferentemente dos grafos. 

* Raiz: É o nó superior mais alto da árvore.
* Aresta: É a ligação entre DOIS nós.
* Nível: A distância da raiz até um nó.
* Profundidade: É o tamanho do caminho percorrido do nó até a raiz.
_____________________________________________________________________
* Pai: É um nó que tem uma aresta apontando para um (Nó Filho).
* Filhos: Um nó que tem um (Nó pai).
* Folhas: Os nós que não têm filhos.


As árvores podem ter representação gráfica que é  mais comum, na qual os nós são representados por círculos e as arestas são representadas por linhas, também temos a representação matricial em que dentro de uma matriz cada linha representa um nó da árvore, assim como, temos a representação por listas, sendo que cada nó é representado por um item da lista.

* Representação matricial:


| Nível | Nó |

|---|---|

| 0 | A |

| 1 | B, C |

| 2 | D, E |

Uma matriz em que cada linha representa um nó da árvore.

* Representação por lista: 

[A, [B, C], [D, E]]

Lista de nós, em que cada nó é representado por um item da lista.

* Árvore BINÁRIA: Uma árvore em que cada nó pode ter no máximo dois filhos.

* Árvore COMPLETA: Uma árvore binária em que todos os níveis, exceto o último, estão completamente cheios.

* Árvore BALANCEADA: Uma árvore em que a diferença entre o número de filhos de cada nó é pequena.

As árvores podem ser utilizadas em uma ampla variedade de aplicações, podendo ser usadas para organizar dados de forma hierárquica, facilitando a localização de dados específicos, implementando algoritmos de busca eficientes, como a busca binária, implementando algoritmos de ordenação eficientes, como a ordenação por inserção, além de serem usadas para representar objetos gráficos complexos, como árvores e edifícios.

> (CUIDADO) Não Confunda !!!

Árvore Genealógica: Uma árvore que representa a ascendência e descendência de uma pessoa.

Árvore de Diretórios: Uma árvore que representa a estrutura de um sistema de arquivos.


* As folhas são os últimos nós de uma árvore, elas são os nós sem filhos, assim como árvores reais (mundo real) onde temos a raiz, os ramos e, finalmente, as folhas.

# Árvores Binárias

Uma árvore binária é uma estrutura de dados caracterizada por ter um elemento distinto, denominado raiz, com dois ponteiros para duas estruturas diferentes, denominadas subárvore esquerda e subárvore direita. Elas são frequentemente usadas para armazenar dados em ordem, por exemplo, uma árvore binária pode ser usada para armazenar números inteiros em ordem crescente, com isso, cada nó da árvore contém um número inteiro e os filhos à esquerda do nó contêm números menores que o número no nó. 

Sendo amplamente utilizada na computação, principalmente em estruturas de dados de busca, porém sendo bastante versátil, usada para uma variedade de tarefas. Algumas das operações básicas que podem ser realizadas em árvores binárias incluem:

* Busca: Encontrar um nó na árvore com um valor específico.
* Inserção: Adicionar um novo nó à árvore.
* Remoção: Remover um nó existente da árvore.


Os sistemas de arquivos usam árvores binárias para armazenar arquivos e pastas, os bancos de dados usam árvores binárias para indexar os dados, elas também são usadas para gerar linguagens de programação, além de serem usadas em algoritmos de aprendizado de máquina e IA. 

Cada nó da árvore contém um valor ou informação associada, e os nós filhos são organizados de acordo com uma relação de ordem. A profundidade de um nó é a distância deste nó até a raiz, assim como, o conjunto de nós com a mesma profundidade é denominado nível da árvore, sendo que a maior profundidade de um nó é a altura da árvore. 

- Uma árvore “estritamente binária” é uma árvore na qual todo nó tem zero ou duas folhas.

A busca binária é um algoritmo que encontra um elemento em uma árvore binária balanceada em tempo O (log n), onde n é o número de elementos na árvore.

Cada nó só tem três atributos:

* value: os dados do nó.
* left_child: o filho da esquerda.
* right_child: o filho da direita.

# Árvores AVL

# Árvores Rubro-Negras;