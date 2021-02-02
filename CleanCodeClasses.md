# Código limpo - Classes
## Objetivo
Sugerir formas de organizar o código de uma forma que fique mais claro.

## Sugestão de Ordenação dos Elementos dentro de uma Classe
O elementos que sofrem mais visitação dentro de uma classe são os Métodos, Propriedades e Construtores, por isso é importante privilegiar a acessibilidade a esses elementos.

1. Constants;
2. Attributes / Properties;
3. Readonly Attributes;
4. Constructors;
5. Interface Methods
6. Public Methods;
7. Private Methods.

Agrupamento pelos verbs em um Controller.

1. GET;
2. POST;
3. PUT;
4. PATCH;
5. DELETE;

## Sobrecarregamento de Construtores e Métodos
Ordene os Construtores e Métodos sobrecarregados pela quantidade de parâmetros/Argumentos (Arity), do menor para o maior.

**Exemplo**:

**Ctor**
> public FeeRepository(){... }

> public FeeRepository(object a){... }

> public FeeRepository(object a, object b){... }

**Métodos**
> public int Sum(int a){... }

> public int Sum(int a, int b){... }

> public int Sum(int a, int b, int c){... }

***


## Utilização de Regions (#region)

### Agrupe elementos por Tipo e/ou Significado.

Faz sentido agrupar itens por tipo, por exemplo todos os Gets de um Controller Web.API, ou por significado, todos os elementos que participam de uma tarefa comum - algumas vezes isso é útil para identificar elementos que talvez não pertençam a essa classe.

### Utilize com sabedoria
Em classes pequenas na maioria das vezes a utilização de regions irá atrapalhar mais do que ajudar, já se a classe for muito grande pode ser útil. Uma boa medida seria a de utilizar regions que abriguem mais de 5 elementos ou 50 linhas de código.

## Comentários
Prefira a utilização de /**/ para comentar um trecho grande de código e // para unidades pequenas de código.

### Evitar comentários óbvios

> //A variável value recebe um inteiro.
> int value = GetValue();
- Evitar comentar código que não é utilizado - versões antigas de classes e métodos, properties, etc...
    - O versionamento de controle serve exatamente para isso, comentar o código compromete a clareza e entendimento do todo.

- Evitar comentários que não estão relacionados ao negócio.
    **Exemplos**:
    - Comentários de humor sobre o código;
    - Comentários sobre código ruim;
    - Comentários de humor para outros membros da equipe, reclamações da empresa, etc.

### Utilize com sabedoria

Comentários ajudam muito na interpretação do código, mas utilize apenas se for extremamente necessário, faça seu código ser alto explicativo.

No exemplo abaixo o comentário só é necessário porque o nome do método não está muito bom, pois dá para interpretar de várias maneiras.

> 😒
> //Calcular a Parcela 
> public decimal GetFeeValue(int x, int y){ }


> 😒
> //Calcular a Parcela --> Comentário redundante, pelo nome do método já dá para saber o que faz.
> public decimal GetCalculatedFee(int x, int y){ } --> Os argumentos não ajudam em nada a dar significado ao método, ainda pode ser melhor.


> 👍
> internal class FeeCalculation{
>    public decimal GetValue(decimal total, int installment){ } --> Nomeando melhor os argumentos temos uma compreensão imediata e o nome do método não é redundante, no contexto em que se encontra é óbvio o que faz e não há necessidade de comentário.
> }