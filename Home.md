# Bem vinda a wiki do IoT-Gateway!

## Decisões arquiteturais

### Porquê node.js?
O node foi escolhido por conta de seu baixo consumo de memória e processamento, objetivo essencial para aplicações que podem ser executadas em um Raspberry Pi por exemplo.

### Porquê Typescript?
A intenção era ter uma estrutura tipada, de forma que o entendimento ficasse mais fácil.

### Porquê mongodb?
* Facilidade na persistência de documentos utilizando apenas javascript
* Baixo consumo de processamento

### Porquê angular 1 como frontend?
A intenção era conseguir ter uma interface boa para uso e a equipe tinha conhecimento prévio da tecnologia.
Decisões como a de não inserir nenhum processo de build, foram tomadas para que fosse possível servir o angular facilmente como um serviço estático do express.js

## Modelo de dados
O modelo de dados foi feito com a intenção de tornar a configuração de triggers para os eventos mais fácil e plugável.
![Modelo](https://www.lucidchart.com/publicSegments/view/037eb6a7-43b4-4c73-a9c6-9621e9f28de2/image.jpeg)