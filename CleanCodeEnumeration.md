# Código Limpo / Enumeradores

## Evitar
> * Evite Enums que possuam apenas um item;
> * Não crie Enums para Versão de APIs, versões de Sistemas operacionais;
>   * Existem formas melhores de se fazer isso;
> * Não crie Enums para valores que são alterados com frequência;
> * Não altere valores de Enums sem ter certeza que esses valores não são usados em sistemas externos;
> * Não aplique System.FlagsAttribute em enums simples;

## Boas práticas
> * Numere explicitamente os itens do Enum;
>   * Forneça um item como None com valor 0;
> * Segundo a Guideline da Microsoft é mais vantajoso do que declarar o enum como Nullable, já que None pode dar um significado diferente que Nullable;
> * Use o enum como int32 a menos que ele seja flags.