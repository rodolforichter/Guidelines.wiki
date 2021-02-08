# Boas práticas na Validação de Objetos

A validação ocorre antes de persistirmos determinado dado no banco de dados.

## Validação Rasa
> * A validação rasa deve verificar se todos os campos obrigatórios na tabela foram preenchidos, mas não se limitar a isso, verificar se todos os campos obrigatórios pelas regras de negócio foram preenchidos;
> * Verificar o length do campo;
> * Verificar se o campo não obrigatório, quando foi preenchido atende aos requisitos para aquele dado.

## Validação Profunda
> * A validação profunda recorre a outros serviços (APIs, Banco de Dados) para verificar se existe consistência no dado;
> * A validação profunda verifica se o dado já não está sendo utilizado;

## Validação Atômica
Algumas vezes não basta verificarmos se determinada informação foi preenchida ou se atende a determinado critério, muitas vezes existe um vínculo entre os dados. Por exemplo, ao atualizar o endereço de uma pessoa na base de dados, seria correto permitir que apenas o Estado fosse atualizado?
> * Não, porque é óbvio que uma alteração no Estado reflete em todos os demais dados, portanto, no caso do endereço não basta apenas verificar se todos os campos estão preenchidos, mas sim, verificar se todos os campos foram alterados e se existe uma consistência aplicando uma checagem externa.

