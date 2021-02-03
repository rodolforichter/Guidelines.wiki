# Separation of Concerns (Separação de preocupação)

O "Separation of concerns" se refere a casos onde uma tarefa é comum em toda a aplicação e ela é centralizada.

Exemplo:
AOP - Programação orientada à Aspectos;
Existem frameworks que oferecem meios para centralizar determinadas tarefas comuns e na maioria das vezes em contextos diferentes;
OOP - Programação Orientada a Objetos
Funciona parecido com o OOP mas a forma de implementação é diferente.

**Vantagem**

No caso de ambos a vantagem é centralizar a forma como lidamos com uma determinada situação, podemos citar como exemplo permissionamento, log, filtros de controle.

**Desvantagens**

Principalmente no caso do AOP haverá uma performance reduzida devido utilização de frameworks que na maioria das vezes precisam utilizar reflection para conseguir realizar a tarefa.