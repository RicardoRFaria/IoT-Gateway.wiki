# Bem vinda a wiki do IoT-Gateway!

## O que é um IoT Gateway
IoT Gateway é uma aplicação (ou dispositivo com aplicação embarcado) responsável por receber requisições de diversos sensores e em algumas situações executar ações. 

Atualmente fala-se em 2 tipos de IoT Gateways, os _Tradicional Gateways_ que não são inteligentes e apenas armazenam a informações para futura transmissão, e os _Smart Gateways_ que além disso, podem fazer ações, tais como:
* Persistir as informações
* Efetuar transformação dos dados recebidos
* Guardar os dados temporariamente para posteriormente transmiti-los para a web
* Executar regras de segurança sobre os dispositivos
* Executar ações com base nos dados recebidos e regras configuradas

Além de requisições diretas dos sensores, em algumas modalidades de IoT Gateway a informação também flui no fluxo contrário, recebendo informações (de configuração por exemplo) e posteriormente transmitindo aos sensores.

Normalmente, o dispositivo que carrega um IoT Gateway atua no campo, em proximidade aos sensores e é levemente mais robusto que eles.

Veja mais em: 
* [What is IoT Gateway?](http://whatis.techtarget.com/definition/IoT-gateway)
* [A brief introduction to IoT gateway](http://ieeexplore.ieee.org/abstract/document/6192937/?reload=true)
* [IOT Gateway: BridgingWireless Sensor Networks into Internet of Things](http://ieeexplore.ieee.org/abstract/document/5703542/)

### Principais players de mercado
Atualmente, destacam-se alguns players no cenário de IoT Gateways, são eles principalmente:
* [Pontes](http://www.eclipse.org/ponte/) uma alternativa free e open source da Eclipse Community para criação de um gateway capaz de tratar segurança e transformação de informações com foco em expor estas informações na web para consumo de outras aplicações.
* [Intel® IoT Gateway Technology](https://www.intel.com.br/content/www/br/pt/embedded/solutions/iot-gateway/overview.html) 
Solução corporativa da Intel para solução de questões relacionadas a segurança em IoT distribuída em hardware próprio.

## Objetivos do projeto
Ser um smart gateway de uso simples, onde usuários cadastrem ações baseados nos dados enviados por um sensor cadastrado.
Como meta inicial, daremos suporte a 2 tipos de ações, são elas:
1. Envio de SMS
2. Envio de Email

## Decisões arquiteturais

### Porquê node.js?
O node foi escolhido por conta de seu baixo consumo de memória e processamento, objetivo essencial para aplicações que podem ser executadas em um Raspberry Pi por exemplo.

### Porquê Typescript?
A intenção era ter uma estrutura tipada, de forma que a manutenção do código fosse facilitada e as regras de negócio pudessem estar ligadas a um contrato de objeto.

### Porquê mongodb?
* Facilidade na persistência de documentos utilizando apenas javascript
* Baixo consumo de processamento

### Porquê angular 1 como frontend?
A intenção era conseguir ter uma interface boa para uso e a equipe tinha conhecimento prévio da tecnologia.
Decisões como a de não inserir nenhum processo de build, foram tomadas para que fosse possível servir o angular facilmente como um serviço estático do express.js

## Modelo de dados
O modelo de dados foi feito com a intenção de tornar a configuração de triggers para os eventos mais fácil e plugável.
![Modelo](https://www.lucidchart.com/publicSegments/view/037eb6a7-43b4-4c73-a9c6-9621e9f28de2/image.jpeg)