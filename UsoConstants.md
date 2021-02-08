# Utilização de Constants

## Boas práticas

> * Prefira a utilização de constants quando uma informação é utilizada em vários lugares;
>   * Evitando duplicação de referências;
> * Antes de criar a constant tenha certeza que já não existe uma constant nativa;
>   * Existem muitas constants nativas do framework, por exemplo string.Empty, Environment.NewLine, DateTime.Today, etc. Adquira o hábito de inspecionar o tipo antes de criar uma nova constante.