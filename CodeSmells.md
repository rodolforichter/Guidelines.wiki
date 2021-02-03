# Code Smells

**Code Smell** é um indicador de problema, não quer dizer que tem um problema, mas pode ter. Exemplos:

> 1. A palavra chave new, pode ser um candidato a Injeção de Dependência, ou não;
> 2. Métodos muito longos;
> 3. Métodos que contém repetição de código;
> 4. Métodos que possuem um swich imenso;
> 5. Métodos contém multiplos if else encadeados.
> 6. God methods, que faz muitas coisas e não tem uma responsabilidade única/coesa;

## Como corrigir isso?

> 1. Extrair um ou mais métodos privados;
> 2. Extrair o código para uma nova classe;
> 3. Utilizar reuso dessas funcionalidades de uma classe externa;
> 4. Para inúmeros if else ou um switch imenso é possível utilizar padrões como Chain of Reponsability, CQRS e outros padrões, mas é preciso bom sendo.



***

