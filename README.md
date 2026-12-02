# Interpreter — Padrão de Projeto Comportamental
Integrante: Luan Schwartz
História: O hotel que precisava aprender a interpretar suas próprias regras

# 1. Resumo
O Interpreter é um padrão comportamental que define uma representação para uma linguagem e fornece um mecanismo para avaliar/interpreter suas expressões. É útil quando existe uma gramática relativamente simples e recorrente, cujas expressões precisam ser avaliadas em diferentes contextos.

Na analogia, um hotel precisa avaliar regras de acesso a áreas restritas. Em vez de programar uma condição específica para cada combinação possível, o sistema representa condições básicas e operadores lógicos como expressões que podem ser combinadas.
Observação importante: a história é uma analogia didática. Um sistema real de autorização pode usar políticas, listas de controle de acesso ou mecanismos especializados; Interpreter é adequado quando existe uma linguagem de regras pequena e explícita a interpretar.

# 2. A história

1 — O começo: o hotel
Um hotel começa pequeno. O recepcionista conhece os hóspedes e funcionários e sabe quem pode entrar em cada área. Existem poucas pessoas e poucas regras.
2 — O problema aparece
O hotel cresce. Chegam funcionários, hóspedes, visitantes, entregadores e prestadores de serviço. Novas áreas são criadas: cozinha, estacionamento, almoxarifado e salas administrativas. Cada área exige regras diferentes.
3 — A tentativa ingênua
O gerente cria uma condição específica para cada situação. Com o tempo, surgem regras repetidas, combinações difíceis de acompanhar e alterações que precisam ser feitas em vários lugares. A solução não escala bem.
4 — A virada
O gerente percebe que precisa representar as regras como uma pequena linguagem. As condições básicas podem ser combinadas por operadores como E, OU e NÃO. O sistema passa a interpretar a expressão montada, em vez de ter uma implementação especial para cada combinação.
5 — A revelação
A solução representa o padrão Interpreter: uma linguagem é descrita por uma gramática, suas expressões são representadas por objetos e cada expressão sabe interpretar sua parte.
6 — A moral
O Interpreter pode ser útil em filtros, fórmulas, regras configuráveis e linguagens pequenas. Não é uma solução universal: uma gramática grande pode gerar muitas classes e tornar o sistema difícil de manter.

# 3. Tabela de ligação entre a história e o padrão

Na história do hotel	No padrão Interpreter
Regras de acesso que o hotel entende	Gramática da linguagem
Contrato comum para avaliar uma regra	Abstract Expression
Condições básicas, como “é funcionário” ou “crachá válido”	Terminal Expression
Combinações E, OU e NÃO	Nonterminal Expression
Dados da pessoa (cargo, crachá, bloqueio)	Context
Gerente/sistema que monta a expressão e solicita sua avaliação	Client
Resultado verdadeiro ou falso da regra	Resultado da interpretação


Exemplo de expressão
Regra da cozinha:

Funcionario AND CrachaValido

Se a pessoa for funcionária e tiver crachá válido, a expressão resulta em verdadeiro. Se uma das condições for falsa, o resultado será falso.

Regra alternativa:

Gerente OR AutorizacaoEspecial

A expressão resulta em verdadeiro se pelo menos uma das condições for verdadeira.

A expressão NOT Bloqueado pode ser combinada com outras condições para negar acesso a pessoas bloqueadas.

# 4. Como o padrão funciona tecnicamente

Uma implementação típica contém:
- AbstractExpression: declara uma operação comum, normalmente interpret(context).
- TerminalExpression: implementa condições atômicas, que não são decompostas em outras expressões.
- NonterminalExpression: implementa operadores ou regras compostas; mantém referências às expressões-filhas e delega a interpretação a elas.
- Context: fornece os dados necessários durante a interpretação.
- Client: constrói ou obtém a estrutura de expressões e inicia a interpretação.
Uma expressão composta pode formar uma árvore. Por exemplo:

Funcionario AND (CrachaValido AND NOT Bloqueado)

A raiz é um operador AND; seus filhos também podem ser expressões compostas ou terminais. A interpretação percorre essa estrutura recursivamente.

# 5. Onde aparece em software real
- Filtros de pesquisa: combinar critérios com AND, OR e NOT.
- Calculadoras e avaliadores de fórmulas: interpretar expressões aritméticas.
- Regras de negócio configuráveis: avaliar condições descritas por uma linguagem pequena.
- Consultas e expressões: interpretar uma sintaxe limitada criada para um domínio específico.
  
# 6. Pontos fortes
- Representa uma gramática de maneira organizada.
- Permite compor expressões a partir de expressões menores.
- Facilita adicionar novas regras ou operadores em linguagens pequenas.
- Separa a representação da linguagem da lógica que consome o resultado.
  
# 7. Pontos fracos
- Uma gramática grande pode gerar muitas classes.
- A árvore de expressões pode ficar complexa.
- Uma implementação recursiva pode exigir cuidado com profundidade e desempenho.
- Para linguagens complexas, um parser dedicado ou uma ferramenta de geração de parsers pode ser mais apropriado.
- Não vale a pena quando poucas condições simples resolvem o problema.
 
# 8. Quando usar e quando evitar
Use quando: a linguagem é pequena, tem gramática estável e suas expressões precisam ser combinadas e avaliadas repetidamente.

Evite quando: a gramática cresce muito, há sintaxe complexa, ou uma sequência simples de condições é suficiente.

# 9. Fontes e referências
- GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John. Design Patterns: Elements of Reusable Object-Oriented Software. Addison-Wesley, 1994.
- Refactoring.Guru. Interpreter. https://refactoring.guru/design-patterns/interpreter
- Wikipedia. Interpreter pattern. https://en.wikipedia.org/wiki/Interpreter_pattern
  
# 10. Fontes das imagens
As imagens dos slides foram geradas por IA para esta apresentação, em 2 de dezembro de 2026. Não foram usadas fotografias de terceiros.
