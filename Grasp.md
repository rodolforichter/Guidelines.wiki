# General Responsability Assignment Software Patterns

Os padrões GRASP são formados por princípios e padrões que visam estabelecer responsabilidade em um projeto Orientado a Objetos.
Procure saber mais no livro "Applying UML and Patterns – An Introduction to Object-Oriented Analysis and Design and the Unified Process" de Craig Larman.

## Criador (Creator)

O objetivo desse pattern é definir qual classe é responsável pela criação de determinado objeto.
Uma classe só pode criar instâncias de determinado objeto quando:
> * Instâncias de B contém ou agregam instâncias da classe A;
> * Instâncias de B registram instâncias da classe A;
> * Instâncias de B reside no mesmo bound context da classe A, portando existe uma afinidade entre elas;
> * Instâncias de B possui dados de inicialização para instanciar a classe A.

Esse pattern como consequência reforça a questão de visibilidade e encapsulamento e se trocarmos a palavra "Criar" por "Injeção" de uma dependência também faz sentido, pois uma classe só pode receber uma injeção de dependência pelos mesmo motivos.

***


## Especialista na Informação (Information Expert)
A classe que possui mais informações sobre determinado assunto é a que deve ser usada para fornecer esses dados.  Se o sistema for pensando com uma abordagem DDD nem precisamos pensar sobre isso, tudo fica bastante óbvio.

## Baixo Acoplamento (Low Coupling)
Esse princípio prima por minimizar dependências e maximizar o reuso, pois quanto menos uma classe estiver acoplada maior é o seu reuso.

### Problemas de Alto Acoplamento
> * Mudanças na classe relacionada força mudanças locais à classe;
> * Interfere negativamente no entendimento da classe;
> * Dificuldade de reuso da classe, que depende da "presença" de outras classes.


> 1. Alta Coesão (High Cohesion)
> 1. Controlador (Controller)
> 1. Polimorfismo (Polymorphism)
> 1. Fabricação/Invenção Pura (Pure Fabrication)
> 1. Indireção (Indirection)
> 1. Variações Protegidas (Protected Variations)
