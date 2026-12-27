---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Instruções personalizadas][previous-lesson]

O Copilot cloud agent pode realizar tarefas em segundo plano, criar uma branch e abrir um pull request pronto para revisão humana.

## Delimitar bem a tarefa

Forneça um objetivo claro, critérios verificáveis e condições de conclusão. Trate o agente como um par programador assíncrono: divida o trabalho em etapas, revise o plano e valide o resultado.

## Atribuir uma issue

1. Crie uma issue intitulada `Code lacks documentation`.
2. Na descrição, solicite comentários TSDoc em funções e métodos onde eles esclareçam o comportamento.
3. Selecione **Assign to Copilot**.
4. Abra o PR gerado e acompanhe a sessão do Copilot.

## Adicionar uma seção de jogos relacionados

Crie outra issue com estes requisitos:

- adicione um helper em `src/lib/` que retorne outros jogos da mesma categoria, exceto o jogo atual;
- exiba uma seção **Related games** na página de detalhes;
- trate o caso em que não existam jogos relacionados;
- adicione testes unitários ao helper;
- execute todos os testes antes de criar o PR.

Atribua a issue ao Copilot cloud agent e aguarde o PR e a sessão serem gerados.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
