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

### Problemas de um Acoplamento alto;
> * Mudanças na classe relacionada força mudanças locais à classe;
> * Interfere negativamente no entendimento da classe;
> * Dificuldade de reuso da classe, que depende da "presença" de outras classes.

### Solução
Atribuir responsabilidades, de forma a minimizar o acoplamento. Esse padrão e o SRP mutuamente se reforçam.

> * Como o acoplamento se manifesta?
> * X tem um atributo que referencia uma instância de Y;
> * X tem um método que referencia uma instância de Y;
> * Pode ser parâmetro, variável local, objeto retornado pelo método;
> * X é uma subclasse direta ou indireta de Y;
> * X implementa a interface Y;
> * A herança é um tipo de acoplamento particularmente forte;

## Tipos de Acomplamento
### Acoplamento de dados

> * Saída de um objeto é entrada de outro;
> * Uso de parâmetros para passar itens entre métodos;

### Acoplamento de Controle

> * Passar flags de controle entre objetos de forma a delegar que outro objeto controle o fluxo;

### Acoplamento de dados Globais

> * Um dado Global que é passível de alteração por múltiplas classes.

### Acoplamento de dados Internos

> * Um objeto altera dos dados locais de outro objeto.

## Alta Coesão (High Cohesion)
Uma classe, além de ter uma responsabilidade única deve ser focada na solução de um problema.

## Controlador (Controller)
Um controlador é uma classe responsável por orquestrar devidamente um processo, isso estabelece um padrão e ajuda a evitar outros problemas.

## Polimorfismo (Polymorphism)
Quando alternativas ou comportamentos relacionados variam com o tipo (classe), atribua as responsabilidades aos tipos usando operações polimórficas.

## Fabricação/Invenção Pura (Pure Fabrication)

**Problema**
Que objeto deve ter a responsabilidade quando você não quer violar "Alta Coesão" e "Baixo Acoplamento", mas as soluções oferecidas pelo "Especialista" não são apropriadas? Atribuir responsabilidade apenas para as classes do domínio conceitual pode levar a situações de maior acoplamento e menor
coesão.

Polêmico esse padrão.

**Solução**
Atribua um conjunto coeso de responsabilidades a uma classe artificial que não representa um conceito no domínio da aplicação, uma classe fictícia que possibilite alta coesão, baixo acoplamento e o reuso.

## Indireção (Indirection)
**Problema**:
> * Onde colocar uma responsabilidade de modo a evitar o acoplamento direto entre duas ou mais classes?
> * Como desacoplar objetos de modo a possibilitar o baixo acoplamento e manter alta a possibilidade de reuso?

**Solução**:
> * Atribua a responsabilidade a um objeto intermediário que faça a mediação entre componentes ou serviços de modo que eles não sejam diretamente acoplados
> * O objeto intermediário cria uma camada de indireção entre os dois componentes que não mais dependem um do outro: ambos dependem da indireção.

## Variações Protegidas (Protected Variants)

**Problema**:
Como projetar objetos, subsistemas e sistemas para que as variações ou instabilidades nesses elementos não tenha um impacto
indesejável nos outros elementos?

**Solução**:

> * Identificar pontos de variação ou instabilidades potenciais;
> * Atribuir responsabilidades para criar uma interface estável em volta desses pontos;
> * Encapsulamento, interfaces, polimorfismo, indireção e padrões: máquinas virtuais e brokers são motivados por este princípio;
> * Evite enviar mensagens a objetos muito distantes;


***

# Fontes
http://www.dsc.ufcg.edu.br/~jacques/cursos/apoo/html/proj1/proj5.htm
https://pt.wikipedia.org/wiki/GRASP_(padr%C3%A3o_orientado_a_objetos)
http://www.facom.ufu.br/~bacala/ESOF/05a-Padr%C3%B5es%20GRASP.pdf