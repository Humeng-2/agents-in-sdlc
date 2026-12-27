---
title: "Exercício 5 - Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nesta lição, você revisará os pull requests criados pelo Copilot cloud agent e solicitará ajustes quando necessário.

## Segurança

O cloud agent possui acesso de leitura ao repositório e acesso de escrita apenas à branch usada para o trabalho. Ele executa em ambiente separado no GitHub Actions e pode ter acesso limitado a recursos externos.

## Revisar a documentação

1. Abra o PR relacionado à documentação.
2. Revise os comentários TSDoc, os cabeçalhos de arquivo e as convenções de TypeScript.
3. Aprove os workflows aguardando autorização.
4. Confirme que as verificações do projeto passam.

## Solicitar alterações

Tagueie `@copilot` em um comentário no PR para solicitar ajustes. Exemplos:

- adicionar cabeçalhos de comentário aos arquivos;
- adicionar comentários TSDoc;
- criar um README que explique a estrutura do aplicativo.

Revise o novo commit e continue iterando até estar satisfeito.

## Revisar os jogos relacionados

Abra o PR da funcionalidade de jogos relacionados e revise o helper, a interface, os testes e as verificações.

## Revisar a acessibilidade

Abra o PR do modo de alto contraste e revise:

- os componentes dos controles;
- o uso do armazenamento local;
- as alterações de CSS;
- os atributos ARIA e a navegação pelo teclado;
- o código responsável por alternar os modos.

> [!NOTE]
> Solicite ajustes ao Copilot por comentários da mesma forma que faria com um membro da equipe.

[previous-lesson]: ../4-managing-agents/
