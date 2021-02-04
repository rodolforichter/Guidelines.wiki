# Boas práticas Web.API

## Atributos de direcionamento do Model Binder

É uma boa prática informar o direcionamento, pois fica mais simples de entender de onde vem a informação em caso de análise/manutenção. Informando, deduzo que há menos trabalho para o .NET descobrir e também seja uma melhor escolha se pensarmos em performance.

**FromBody**
Olha no body e escolhe um formatter baseado no content-type.

**FromForm**
Dados de UrlFormEnconde enviados.

**FromHeader**
Olha dentro do Header do Http.

**FromQuery**
Query string.

**FromRoute**
Olha dentro do MVC route data.

**FromServices**
Para injetar um service do Container DI.