![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/estr_arvo02.png?raw=true)

Imagine uma árvore genealógica com relacionamentos de todas as gerações: 

* Avós, 
* Pais, 
* Filhos, 
* Irmãos e assim por diante. 

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/estr_arvo01.jpg?raw=true)

Árvore Genealógica: Uma árvore que representa a ascendência e descendência de uma pessoa.

# Uma Árvore ou um Galho?

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/estr_arvo11.png?raw=true)

Uma árvore é uma estrutura de dados não linear que representa dados de forma hierárquica. Ela é composta por um conjunto de entidades chamadas nós, que são conectados por arestas. Cada nó contém um valor ou dados e pode ou não ter um nó filho. 

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/estr_arvo05.png?raw=true)

O primeiro nó da árvore é chamado de raiz, se este nó raiz é conectado por outro nó, a raiz é então um nó pai e o nó conectado é um nó filho, e as ligações são chamadas de arestas.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/estr_arvo06.png?raw=true)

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


| Nível| Nó |

 | --- | --- |

 |  0  |  A  |

 |  1  |  B, C |

 |  2  |  D, E |

Uma matriz em que cada linha representa um nó da árvore.



* Representação por lista: 

    [A, [B, C], [D, E]]


Lista de nós, em que cada nó é representado por um item da lista.


* Árvore BINÁRIA: Uma árvore em que cada nó pode ter no máximo dois filhos.

* Árvore COMPLETA: Uma árvore binária em que todos os níveis, exceto o último, estão completamente cheios.

* Árvore BALANCEADA: Uma árvore em que a diferença entre o número de filhos de cada nó é pequena.

> EXEMPLO DE COMO UMA ÁRVORE PODE SER COMPLEXA:


![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/estr_arvo13.png?raw=true)


As árvores podem ser utilizadas em uma ampla variedade de aplicações, podendo ser usadas para organizar dados de forma hierárquica, facilitando a localização de dados específicos, implementando algoritmos de busca eficientes como a busca binária, implementando algoritmos de ordenação eficientes como a ordenação por inserção, além de serem usadas para representar objetos gráficos complexos, como árvores e edifícios.


* As folhas são os últimos nós de uma árvore, elas são os nós sem filhos, assim como árvores reais (mundo real) onde temos a raiz, os ramos e, finalmente, as folhas.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/estr_arvo07.jpg?raw=true)


# Árvore Binária

Uma árvore binária é uma estrutura de dados caracterizada por ter um elemento distinto, denominado raiz, com dois ponteiros para duas estruturas diferentes, denominadas subárvore esquerda e subárvore direita. 



Elas são frequentemente usadas para armazenar dados em ordem, por exemplo, uma árvore binária pode ser usada para armazenar números inteiros em ordem crescente, com isso, cada nó da árvore contém um número inteiro e os filhos à esquerda do nó contêm números menores que o número no nó. 

Algumas das operações básicas que podem ser realizadas em árvores binárias incluem:

* Busca: Encontrar um nó na árvore com um valor específico.
* Inserção: Adicionar um novo nó à árvore.
* Remoção: Remover um nó existente da árvore.


Os sistemas de arquivos usam árvores binárias para armazenar arquivos e pastas, os bancos de dados usam árvores binárias para indexar os dados, elas também são usadas para gerar linguagens de programação, além de serem usadas em algoritmos de aprendizado de máquina e IA. 

Cada nó da árvore contém um valor ou informação associada, e os nós filhos são organizados de acordo com uma relação de ordem. A profundidade de um nó é a distância deste nó até a raiz, assim como, o conjunto de nós com a mesma profundidade é denominado nível da árvore, sendo que a maior profundidade de um nó é a altura da árvore. 

- Uma árvore “estritamente binária” é uma árvore na qual todo nó tem zero ou duas folhas.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/arvobin02.png?raw=true)

A busca binária é um algoritmo que encontra um elemento em uma árvore binária balanceada em tempo O (log n), onde n é o número de elementos na árvore.

Cada nó só tem três atributos:

* value: os dados do nó.
* left_child: o filho da esquerda.
* right_child: o filho da direita.




# Árvore Balanceada ou AVL ?


Uma árvore AVL é uma árvore binária de busca (Auto Balanceada), ou seja, uma árvore que garante que a altura de qualquer nó na árvore seja no máximo dois a mais do que a altura de seu filho mais alto, garantindo que a complexidade das operações de busca, inserção e remoção na árvore seja O(log n), onde (n) é o número de elementos na árvore, sendo as árvores de busca balanceada mais simples e eficientes, amplamente utilizadas em aplicações práticas. 

* Inventada por (Adelson-Velskii e Landis) em 1962.

As alturas das duas maiores sub-árvores, a partir de cada nó, não podem ultrapassar, em módulo, uma unidade garantindo que a árvore sempre esteja balanceada, o que é importante para garantir que as operações de busca, inserção e remoção tenham complexidade O(log n). A medida em que as operações de inserção e remoção são efetuadas, a árvore é balanceada, para isso, são utilizados critérios para definir balanceamento, como restrições impostas na diferença das alturas das sub-árvores de cada nó. 

Para todo nó (v) em uma árvore AVL, a altura de suas duas sub-árvores, esquerda e direita, difere em módulo de no máximo uma. Essa propriedade garante que a altura de qualquer nó na árvore seja no máximo dois a mais do que a altura de seu filho mais alto.

A inserção em uma árvore AVL é semelhante à inserção em uma árvore binária de busca, mas utilizando rotações para a esquerda ou para a direita.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/estr_arvo12.png?raw=true)

Ao inserir um novo nó na árvore, verifica-se se árvore ainda está balanceada, se não estiver, faça-se as rotações necessárias até equilibrá-la.

- Se houver um desbalanceamento na sub-árvore da direita do filho da esquerda do nó, faça uma rotação dupla à direita.

- Se houver um desbalanceamento na sub-árvore da esquerda do filho da esquerda do nó, faça uma rotação simples à direita.

- Se houver um desbalanceamento na sub-árvore da direita do filho da direita do nó, faça uma rotação simples à esquerda.

- Se houver um desbalanceamento na sub-árvore da esquerda do filho da direita do nó, faça uma rotação dupla à esquerda.


# Árvores Rubro-Negras;


Uma árvore rubro-negra é uma árvore binária de busca onde cada nó tem um atributo de cor, vermelho ou preto. Além dos requisitos ordinários impostos pelas árvores de busca binárias, as árvores rubro-negras tem os seguintes requisitos adicionais:


- Um nó é vermelho ou preto.
- A raiz é preta.
- Se um nó é vermelho, então ambos os filhos são pretos.
- Para todo caminho que vai da raiz até uma folha, o número de nós pretos é o mesmo.


![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/arvorubro02.png?raw=true)

O balanceamento é mantido por um bit extra em cada nó que determina se ele é “vermelho” ou “preto” dentro do conjunto de regras que rege a árvore, cada nó também conta com os campos dados do nó, filho esquerdo do nó, filho direito do nó e pai do nó. Uma árvore rubro-negra estará sempre balanceada, pois segue um conjunto de regras, como por exemplo a de que cada novo nó inserido na árvore, obedece o esquema de menor para o lado esquerdo e maior para o lado direito ou aquela regra que nos mostra que todos os caminhos a partir da raiz até qualquer folha passam pelo mesmo número de nós pretos. Os nós vermelhos que não sejam folhas possuem apenas filhos pretos.

- A cada vez que uma operação é realizada na árvore, testa-se este conjunto de propriedades e são efetuadas rotações e ajuste de cores até que a árvore satisfaça todas estas regras.


A implementação de uma árvore rubro-negra em Java, por exemplo, envolve a inserção e remoção de nós, bem como a manutenção das propriedades da árvore existindo muitas maneiras de implementa-la. Você pode começar criando uma classe para representar um nó da árvore. Cada nó deve ter um valor, um ponteiro para o filho esquerdo, um ponteiro para o filho direito, um ponteiro para o pai e um campo de cor (vermelho ou preto), em seguida, você pode criar uma classe para representar a própria árvore, que deve ter um ponteiro para a raiz da árvore.





