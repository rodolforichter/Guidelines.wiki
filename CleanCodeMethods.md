# Métodos - Clean Code

## Métodos que fazem muitas coisas
Métodos que fazem muitas coisas são um indício de que algo está errado, pois isso também é um acoplamento, o método também deve ser coeso, especialista em alguma tarefa, ter uma responsabilidade única.
Métodos que realizam muitas tarefas são difíceis de dar manutenção e impossíveis de testar com precisão.

## Quantidade máxima de linhas
Recomendação de no máximo 10 linhas.
Na maioria das vezes métodos que possuem mais de 10 linhas de código estão fazendo mais do que deveriam, são difíceis de ler e de encontrar bugs. É importante ter atenção nesses aspectos que são "code smells" de código mal escrito.

## Métodos com mais de 2 parâmetros
Na maioria das vezes é difícil a atender essa recomendação, mas é importante ter esse parâmetro como ponto de atenção.
Em métodos com muitos parâmetros é difícil garantir a segurança do tipo, fácil de passar um parâmetro errado e cada vez mais difícil de testar.

