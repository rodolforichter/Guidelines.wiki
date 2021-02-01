# Nomenclatura de Métodos

**Utilização de Pascal Case.**

Para nomear métodos pense no contexto do método e escolha um nome que reflita uma ação, um verbo no infinitivo.

Imagine que o método abaixo já está no contexto de uma classe chamada BankRepository, bastaria utilizar o verbo no infinitivo.

**Exemplo**

> public void Add(...){ }

Em algumas circunstâncias, quando o método não está sendo utilizado dentro de um contexto bem definido, pode ser importante adicionar uma informação extra para deixar claro que estamos adicionando um banco, mas na maioria das vezes a combinação do nome da instância com o nome do método já resolveria.

**Exemplo**

> public void Add**Bank**(...){ } --> Nesse contexto "solto" é importante ter mais informação;

> _bankRepository.Add(...){ } --> Aqui está em um contexto que descarta a necessidade de adicionar Bank no nome do método;


## Assíncronos

**Padrão**: [Verbo]Async

Adicione o Async como sufixo do método.

> public void AddAsync(...){ }

> public Task<BankDto> GetBankAsync(...){ }

***

## Para obter uma lista de Itens

Todos os itens.
**Padrão**: GetAll

> public IEnumerable<BankDto> GetAll(){ }

> public <Task<IEnumerable<BankDto>> GetAllAsync(){ }


## Lista de Itens por um Filtro
**Padrão**: GetBy[Property]

> public IEnumerable<BankDto> GetByUf(){}

> public Task<IEnumerable<BankDto>> GetByUfAsync(){ }


## Carregam um único objeto pela PK Id
**Padrão**: Load

> public BankDto Load(int id){ }


## Procuram por um único objeto utilizando um critério
> Padrão: FindBy[Property]
> public BankDto FindByName(string name){ }


## Efetuam uma validação
**Padrão**: Is[VerifiedCondition], Has[VerifiedCondition], Checked[VerifiedCondition]

> public IsUniqueCpf(string cpf){ }


## Efetuam uma validação com Exception
**Padrão**: Check[VerifiedCondition]

> public CheckUniqueCpf(string cpf){ } -->  **Obs**: Não recomendada, apenas em casos muito especiais.