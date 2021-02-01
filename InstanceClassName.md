# Nomeando instâncias de Classe

1. Utilize Camel Case;
2. Utilize underscore(_) quando for membro de classe;

**Exemplo**:
> private readonly ICarRepository _carRepository;

## Evite nomes que não acrescentam significado algum ao objeto.
**Exemplo**: 
> private readonly ICarRepository _auxRep;

## No escopo de métodos
**Exemplo**:

> public void AddCar(Car car){

>  var carRepository = null;

> }

## Práticas ruins **(Não faça!)**

É melhor colocar o tipo primeiro, isso é mais intuitivo na hora que procuramos a instância pelo intellisense;
> <strike>var repositoryCar</strike>

Evite esse tipo de coisa.
> <strike>var xptoRepository</strike>

Dois idiomas diferentes na nomenclatura
> <strike>var timeMinutos</strike>
