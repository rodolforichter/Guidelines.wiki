# Encapsulamento

Seja o mais restritivo possível. Encapsulamento é algo muito importante para a aplicação correta de todos os princípios existentes.

## Testes Unitários ([assembly: InternalsVisibleTo("Test")])
Um teste unitário não deve ser um motivo para tornarmos um objeto public, a forma correta é decorar a classe que desejamos tornar visível com o attributo de namespace: [assembly: InternalsVisibleTo("Test")]