# Nomenclatura de Tipos de Classes

**Convenção**: Pascal Case

**Classes Especiais (Artefatos de Arquitetura)**
_[ObjectName][ClassType]_

**Controller**
> **Padrão**: [ObjectName]Controller |   **Exemplo**: BankController


***


**Events**
> **Padrão**: [ObjectName][Action]Event |  **Exemplo**: BankUpdatedEvent

***

**ValueObjects**
> **Padrão**: [ObjectName]Vo | **Exemplo**: CpfVo


***

**ViewModel**
> **Padrão**: [ObjectName]ViewModel | **Exemplo**: BankViewModel


***


**DataTransferObject**
> **Padrão**: [ObjectName]Dto | **Exemplo**: BankDto


***

**Command**
> **Padrão**: [Action][ObjectName]Command | **Exemplo**: AddBankCommand


***

**Handler **(CommandHandler)
> **Padrão**: [Action][ObjectName]Handler | **Exemplo**:  AddBankCommandHandler


***

**Repository**
> **Padrão**: [ObjectName]Repository | **Exemplo**: BankRepository