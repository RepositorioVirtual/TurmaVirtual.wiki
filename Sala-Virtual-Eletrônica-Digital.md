## Álgebra de Boole e suas Expressões Booleanas

> MAS QUEM É BOOLE ?

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/boole01.jpg?raw=true)

George Boole foi um matemático e filósofo britânico, nascido em Lincoln na Inglaterra, em 2 de novembro de 1815. Ele é considerado um dos fundadores da computação moderna, por ter desenvolvido a álgebra booleana, um sistema matemático que representa a lógica proposicional.

Conhecido por ser autodidata, começou a estudar matemática aos 12 anos de idade e publicou seu primeiro artigo matemático aos 16 anos, e aos 20 anos já havia publicado um livro sobre equações diferenciais (OH LOCO). Existe uma crença generalizada de que Boole era principalmente um lógico, mas ele se tornou um matemático reconhecido muito antes de ter escrito uma única palavra sobre lógica. Em 1838, ele escreveria seu primeiro artigo matemático, mas somente em  1854, ele publicou seu livro mais importante, "Uma investigação das leis do pensamento", no qual ele desenvolveu a álgebra booleana usando apenas dois valores, verdadeiro e falso, para representar a lógica proposicional, sendo considerada inclusive, uma contribuição fundamental para o desenvolvimento da computação moderna, sendo usada em todos os computadores para representar e processar informações lógicas.

George Boole morreu de pneumonia em 8 de dezembro de 1864, aos 49 anos de idade. ✞

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/boole02.jpg?raw=true)

> O que é Álgebra Booleana? 

A álgebra booleana é um sistema matemático composto por operadores, regras, postulados e teoremas que representam as proposições, suas funções e variáveis. Assim como na álgebra convencional, os valores pode-se se assumir apenas um valor dentre os possíveis traduzidos como {Falso e Verdadeiro} no raciocínio humano, {Ligado e Desligado} em circuitos de chaveamento, {0 e 1} no sistema binário, e {0v, +5v} na eletrônica digital. 


- AND simbolizado por (.): representa a conjunção de duas proposições (produto lógico). 
Se duas proposições são verdadeiras, então a conjunção também é verdadeira.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/EletroDigi_And.PNG)

- OR simbolizado por (+): representa a disjunção de duas proposições (soma lógica). 
Se pelo menos uma das proposições é verdadeira, então a disjunção também é verdadeira.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/6af0db9c3c39a8b8ea8f896140b77f68b7239e7a/img3.PNG)

Os dois (AND, OR) correspondem, respectivamente, às operações de interseção e união da teoria dos conjuntos;


Também existe uma negação (NOT), que nega o valor de uma proposição ou complemento.
- NOT : Se o sinal de entrada for 0 ela produz uma saída 1, se a entrada for 1 ela produz uma saída 0.

- ![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/EletroDigi_Not.PNG)
- ![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/Eletro_Not_2.PNG)


## Teorema de Morgan

O teorema de Morgan é um princípio fundamental na teoria de conjuntos e álgebra booleana que estabelece duas regras importantes que descrevem a relação entre as operações de união e interseção, assim como a relação entre a negação de conjuntos. O teorema leva o nome do matemático britânico Augustus De Morgan, que foi formulado no século XIX. Existem duas formas do teorema de Morgan, uma relacionada à união e à negação, e outra relacionada à interseção e à negação.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/Ele_Morg_1.PNG)

Teorema de Morgan para a união e a negação: O teorema estabelece que a negação da união dos conjuntos é igual à interseção de suas negações: 

[ \neg (A \cup B) = \neg A \cap \neg B ]

Teorema de Morgan para a interseção e a negação: O teorema estabelece que a negação da interseção de dois conjuntos é igual à união de suas negações: 

[ \neg (A \cap B) = \neg A \cup \neg B ]

Esses regulamentos são fundamentais em matemática e têm aplicações em lógica, álgebra booleana, teoria de conjuntos e diversas áreas onde se manipulam conjuntos e operações relacionadas a eles. Ajuda a simplificar expressões e realizar manipulações algébricas no contexto de conjuntos e lógica.


## Mapas de Karnaugh


O mapa de Karnaugh é mais uma técnica criada para simplificar uma expressão lógica ou até mesmo converter uma tabela verdade em um circuito lógico, tudo isso de forma simples e metódica. São ferramentas gráficas usadas no design e simplificação de circuitos lógicos no âmbito da teoria do design de circuitos digitais. Esses mapas ajudam a simplificar expressões algébricas de funções booleanas, o que facilita a implementação e otimização de circuitos.

![](https://github.com/RepositorioVirtual/TurmaVirtual/blob/main/Ele_kar_1.PNG)

Karnaugh prove um método sistemático para simplificação de expressões Booleanas que, se usado adequadamente, produz uma expressão de soma-de-produtos ou produto-de-somas mínima. Um mapa de Karnaugh também é similar a uma Tabela-Verdade porque todos os valores possíveis das variáveis de entrada e a saída resultante para cada valor estão presentes no mapa. Um arranjo de “células” no qual cada célula representa um valor binário das variáveis de entrada e o mesmo pode ser utilizado para expressões com duas, três, quatro e cinco variáveis. Para um número maior de células, existe um outro método chamado de “Quine- McClusky”.

O número de células numa mapa de Karnaugh e igual ao número de total de combinações possíveis das variáveis de entrada que e igual ao número de linhas da Tabela-Verdade. Uma expressão booleana tem que estar primeiro na forma padrão antes de usarmos o mapa de Karnaugh. Se uma expressão não estiver na forma padrão, então ela deve ser convertida para a forma padrao usando o procedimento abordado anteriormente ou através de expansão numérica.

## Circuitos Aritméticos

Circuitos aritméticos na eletrônica digital referem-se a circuitos eletrônicos projetados para executar operações aritméticas, como adição, subtração, multiplicação e divisão, em números binários. Estes circuitos são fundamentais em muitas aplicações, incluindo processadores de computadores, calculadoras, sistemas de controle e muito mais. 

Aqui alguns dos principais circuitos aritméticos utilizados na eletrônica digital:

- Somador Binário;
- Subtrator Binário;
- Multiplicador Binário; 
- Divisor Binário;
- Comparador;
- Multiplexador;
- Demultiplexador;
- Registradores;

Sendo que:

- Um somador binário é um circuito que realiza a adição de números binários. Existem diferentes tipos de somadores, como o somador completo (full adder) e o somador meio-subtrator (half adder).

- Um subtrator binário é um circuito que executa a subtração de números binários. É construído usando somadores binários e pode ser um subtrator completo (full subtractor) ou meio-subtrator (half subtractor).

- Um multiplicador binário é um circuito que executa a multiplicação de dois números binários. Pode ser implementado usando técnicas como multiplicação parcial, multiplicação de Booth, ou multiplicação sequencial.

- Um divisor binário é um circuito que executa a divisão de dois números binários. A divisão binária é um processo mais complexo e geralmente requer múltiplos ciclos de clock para concluir a operação.

- Um comparador binário é um circuito que compara dois números binários e determina sua relação (igual, maior ou menor). Pode ser usado para operações de controle ou para tomada de decisões em lógica digital.


- (Embora não seja diretamente um circuito aritmético), um multiplexador é um componente essencial em muitos circuitos aritméticos. Ele é usado para selecionar uma das várias entradas com base em sinais de controle.

- (Assim como o multiplexador), o demultiplexador é um componente importante em circuitos aritméticos. Ele roteia um sinal de entrada para uma das várias saídas com base em sinais de controle.

- Os registradores são elementos de memória usados para armazenar temporariamente dados em um circuito aritmético, essenciais para operações sequenciais.

Todos estes circuitos aritméticos são essenciais para o processamento eficiente de dados em sistemas digitais, proporcionando a base para uma ampla gama de aplicações eletrônicas.

 
## Flip-Flop 

Um flip-flop é um circuito digital sequencial que é capaz de armazenar um bit de informação. Ele é composto por duas saídas, Q e Q̅, que representam os dois estados possíveis do flip-flop: 1 e 0. O flip-flop também possui uma ou mais entradas, que são usadas para controlar o seu estado.

Existem vários tipos de flip-flops, mas os mais comuns são:

- Flip-flop (RS): possui duas entradas, R (reset) e S (set). Quando a entrada R é ativada, o flip-flop é resetado para o estado 0. Quando a entrada S é ativada, o flip-flop é setado para o estado 1.

- Flip-flop (JK): possui duas entradas, J e K. Quando a entrada J é ativada, o flip-flop comuta para o estado 1. Quando a entrada K é ativada, o flip-flop comuta para o estado 0. Se ambas as entradas J e K forem ativadas simultaneamente, o flip-flop comuta para o seu estado complementar.

- Flip-flop (D): possui uma entrada, D. O flip-flop armazena o valor da entrada D na borda de subida do sinal de clock.

- Flip-flop (T): possui uma entrada, T. O flip-flop comuta para o seu estado complementar na borda de subida do sinal de clock.


> Onde são aplicados na eletrônica digital ?

- Memória: flip-flops podem ser usados para armazenar dados na memória, como em chips de memória RAM e ROM.

- Contadores: flip-flops podem ser usados para construir contadores, que são circuitos que contam o número de pulsos recebidos em uma entrada.

- Registradores: flip-flops podem ser usados para construir registradores, que são circuitos que armazenam um conjunto de bits de dados.

- Máquinas de estado: flip-flops podem ser usados para construir máquinas de estado, que são circuitos que controlam o comportamento de um sistema com base no seu estado atual e nas suas entradas.



