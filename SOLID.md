Princípios Básicos de Arquitetura

## Objetivo

Informar a necessidade de se estudar/praticar SOLID, possui essa base é mais importante que saber qualquer tecnologia. Aqui coloco apenas algumas descrições bem resumidas, mas qualquer programador tem como obrigação saber isso.

## Princípio da Responsabilidade única / SRP
Uma classe deve ter apenas uma razão para mudar;

"There should never be more than one reason for a class to change" _
-Robert C. Martin

# Argumentos
* Torna a classe mais reusável e consequentemente o sistema mais flexível;
* Facilita a manutenção, pois tendo apenas uma responsabilidade é possível atacar cada questão isoladamente, de forma mais simples;
* A quebra de apenas uma responsabilidade afeta menos a aplicação, essa quebra isolada é mais simples de tratar;
  * Mais fácil de debugar a funcionalidade.
* Maior legibilidade e compreensão da classe;
* Torna possível ser mais assertivo nos testes unitários.


***

## Princípio do Aberto/Fechado / OCP

"Software entities (classes, modules, functions, and so on) should be open for extension but closed for modification."
-Bertrand Meyer


