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


