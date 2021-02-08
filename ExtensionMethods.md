# Extension Methods 

_Extension methods_ é um artefato de arquitetura muito interessante para desacoplar classes, evitando a herança e também para extender comportamentos de tipos (primitivos), além de evitar a redundância de código. Mas deve-se ter cuidado para não poluir a solution com um monte de _Extension Methods_.

## Alguns cuidados devem ser tomados

> * O Extension Method que você quer criar realmente será utilizado por várias classes?
> * Já não existe algum método que atende à necessidade do próprio framework?
>   * Pior do que repetir código é repetir a solução;
> * Já não existe algum método customizado na própria solution que atende à necessidade?
>   * Pior do que repetir código é repetir a solução;
> * Extension Methods necessitam dos mesmos cuidados que devemos ter com métodos comuns em relação a Clean Code.

## Nomenclatura de Extension Methods

Quando for nomear _Extension Methods_ se guie pelos nomes que são utilizados pelo próprio .NET Framework, Parse, Convert, To[type], etc...