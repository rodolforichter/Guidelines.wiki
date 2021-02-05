# Nomenclatura de Namespaces

Seguindo as mesmas convenções que a Microsoft usa para seus namespaces, Pascal Casing.

**Padrão**: [CompanyName].[ProductName].[Module].[...] ou [ProductName].[Module][...]

**Exemplo**: EmpresaX.ECommerce.Stock.DataTransferObjects ou ECommerce.Stock.DataTransferObjects

## Pontos de atenção

> * O namespace deve englobar objetos que possuam a mesma responsabilidade;
> * O namespace deve ir até o nível principal dos objetos, por exemplo: System.Collections contém IList, ArrayList, Queue, etc...
>   * Seria incorreto <strike>System.Collections.IList, System.Collections.ArrayList</strike>, o que ocorre muito quando os objetos são criados dentro de uma estrutura de organização por negócio, separados por pasta.

