Princípios Básicos de Arquitetura

## Objetivo

Informar a necessidade de se estudar/praticar SOLID; possuir essa base é mais importante que saber qualquer tecnologia. Aqui coloco apenas algumas descrições bem resumidas, interessante ler mais sobre o assunto caso seja novidade ou não esteja claro.

## Princípio da Responsabilidade única / SRP
Uma classe deve ter apenas uma razão para mudar;

"There should never be more than one reason for a class to change" _
-Robert C. Martin

# Argumentos
> * Torna a classe mais reusável e consequentemente o sistema mais flexível;
>   * Uma God Class não pode ser reaproveitada, pois não se encaixa em nenhum contexto devido as múltiplas responsabilidades.
> * Facilita a manutenção, pois tendo apenas uma responsabilidade é possível atacar cada questão isoladamente, de forma mais simples;
> * A quebra de apenas uma responsabilidade afeta menos a aplicação, essa quebra isolada é mais simples de tratar;
>   * Mais fácil de debugar a funcionalidade.
> * Maior legibilidade e compreensão da classe;
> * Torna possível ser mais assertivo nos testes unitários.


***

## Princípio do Aberto/Fechado / OCP

"Software entities (classes, modules, functions, and so on) should be open for extension but closed for modification."
-Bertrand Meyer

Isso significa que quando criamos uma classe devemos ter em mente que seus comportamentos public/protected permitam alteração pelo "lado de fora" sem alterar o código original, (evitar a alteração do próprio método da classe), ou seja, minimizar a necessidade de revisitação e alteração de métodos internos de uma classe base.

Existem várias formas de se resolver uma violação do OCP, depende muito do contexto, que pode ser:
> * Injeção de dependência;
> * Utilização de Extension Methods;
> * Utilização de virtual methods, abstract methods.

# Argumentos
Quando o OCP é violado muito provavelmente a aplicação entrará num ciclo de "Corrige um problema, causa um novo..."


***

## Princípio da Substituição de Liskov (LSP)

O princípio estabelece que um objeto do tipo T deve ser substituível pelo tipo S, onde o tipo S é um subtipo de T.
Uma violação mais comum do LSP seria a checagem, a partir da classe base, de seus subtipos, se for necessário fazer isso é melhor não existir essa herança.
Sugiro ler mais sobre isso na internet.


***

## Princípio da Segregação de Interface / ISP

_"Many client-specific interfaces are better than one general-purpose interface."_
-Robert C. Martin

O princípio estabelece que é melhor depender de várias interfaces pequenas e coesas do que de uma mais abrangente e menos coesa, sendo que, o propósito de uma interface deve ser único, coeso e pequeno. Quando temos interfaces grandes, na maioria das vezes elas determinam responsabilidades muito extensas.

# Argumentos
> * Não força classes a implementar funções das quais elas realmente não precisam;
>   * Caso a classe precisar de mais funcionalidade ela pode implementar múltiplas interfaces.
> * Ajuda a estabelecer contratos mais comprometidos com o princípio SRP.


***

## Princípio da Inversão de Dependência / DIP

_"One should "depend upon abstractions, [not] concretions."
-Robert C. Martin

O princípio estabelece que devemos depender de abstrações e não de classes concretas. Isso quer dizer que devemos depender de interfaces e não de classes concretas e existem muitos benefícios em atender esse princípio.
Utilizando esse princípio conseguimos injetar as dependências, o que também facilita os testes unitários.

É importante informar que esse princípio também se aplica a objetos .NET e não apenas custom objects, o correto é utilizar IList e não List, ou mesmo IEnumerable, tudo depende das suas necessidades.

Quando aplicamos o DIP devemos lembrar do ISP, pois uma classe concreta na maioria das vezes implementa várias interfaces, então, devemos escolher a abstração que atende as nossas necessidades mais restrita possível àquela tarefa.

# Argumentos

* > Quando dependemos de interfaces podemos criar novas implementações sempre que for necessário atender modificações;
* > Podemos testar novas implementações mais eficazes;
* > Podemos testar mais facilmente;
* > Atendemos melhor o SRP e ISP.

