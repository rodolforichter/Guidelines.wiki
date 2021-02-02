Princípios Básicos de Arquitetura

## Objetivo

Informar a necessidade de se estudar/praticar SOLID; possuir essa base é mais importante que saber qualquer tecnologia. Aqui coloco apenas algumas descrições bem resumidas, interessante ler mais sobre o assunto caso seja novidade ou não esteja claro.

## Princípio da Responsabilidade única / SRP
Uma classe deve ter apenas uma razão para mudar;

"There should never be more than one reason for a class to change" _
-Robert C. Martin

# Argumentos
> * Torna a classe mais reusável e consequentemente o sistema mais flexível;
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

O princípio estabelece que é melhor depender de várias interfaces pequenas do que de uma mais abrangente, sendo que, o propósito de uma interface deve ser único e pequeno. Quando temos interfaces grandes, na maioria das vezes elas determinam responsabilidades muito extensas.

# Argumentos
> * Não força classes a implementar funções das quais elas realmente não precisam;
> * Ajuda a estabelecer contratos mais comprometidos com o princípio SRP.

