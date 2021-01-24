**5. Arquitetura**  
Por se tratar de uma aplicação com vários módulos com alta necessidade escalabilidade e resiliência, foi escolhido uma arquitetura baseado em micro serviços. Abaixo se encontra uma lista das tecnologias selecionadas para construção da aplicação, juntamente com padrões de projetos e comunicação que podem ser utilizados durante o seu desenvolvimento

**5.1 Tecnologias**

[Kotlin](https://kotlinlang.org/)  
[NodeJS](https://nodejs.org/en/)  
[VueJS](https://vuejs.org/)  
[Flutter](https://flutter.dev)  
[MongoDB](https://flutter.dev)  
[Redis](https://flutter.dev)  

**5.2 Padrões de Projetos**  
[Builder](https://refactoring.guru/pt-br/design-patterns/builder)  
[Factory](https://refactoring.guru/pt-br/design-patterns/builder)  
[Strategy](https://refactoring.guru/pt-br/design-patterns/builder)  
[Command](https://refactoring.guru/pt-br/design-patterns/builder)  
[SAGA](https://refactoring.guru/pt-br/design-patterns/builder)  

**5.3 Dívidas Técnicas**  
O termo "dívida técnica" foi definido por Ward Cunningham. e descreve a dívida que a equipe de desenvolvimento assume quando escolhe um design ou abordagem fácil de implementar no curto prazo mas com grande impacto negativo no longo prazo.

Todas as dívidas técnicas deverão ser registradas no board respectivo para serem quitadas quando necessária.


**5.4 Serviços REST**  
Na aplicação temos vários tipos de comunicação, mas a principal continuará sendo através de serviços REST e por conta disso, definimos alguns padrões para a exposição desses endpoints  

Todas as urls devem ser composta por: ${protocolo}://{dominio}/api/{versao}/{recurso}
OBS: O recurso deve ser separado por hífen caso seja mais de uma palavra

secaoPersonalizada **ERRADO**  
secao_personalizada **ERRADO**  
secao-personalizada **CERTO**  

Recuperar por ID:  
GET https://exemplo/api/v1/aluno/1 **CERTO**  
GET https://exemplo/api/v1/aluno/buscar/1 **ERRADO**  
  
Recuperar Todos:  
GET https://exemplo/api/v1/aluno **CERTO**  
GET https://exemplo/api/v1/aluno/buscar-todos **ERRADO**  



