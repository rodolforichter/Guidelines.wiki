# Variáveis static

Qualquer objeto que é marcado como static não é coletado pelo GC, logo isso pode causar problemas de memória dependendo do contexto.
Campos static devem ser utilizados para compartilhar algum dado entre múltiplas instâncias.

# Finalizers
É melhor deixar por conta do .NET gerenciar a finalização de objetos, e não criar finalizers que podem ser chamados no momento errado assim gerando exceptions.