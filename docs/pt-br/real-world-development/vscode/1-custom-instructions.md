---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Arquivos de instruções permitem indicar não apenas o que Copilot deve criar, mas como o código deve ser estruturado.

Neste exercício, você vai:

- explorar instruções globais e instruções com escopo por caminho;
- gerar um primeiro componente de dados para a filtragem;
- adicionar um novo padrão global ao repositório;
- confirmar o impacto desse padrão no código gerado.

## Arquivos de instruções

Há dois tipos principais:

- `.github/copilot-instructions.md`, aplicado a todas as solicitações ao repositório;
- `.github/instructions/*.instructions.md`, aplicado a linguagens, tipos de arquivo ou tarefas específicas.

## Explorar as instruções

1. Abra `.github/copilot-instructions.md`.
2. Revise os padrões de código e a estrutura do repositório.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
4. Abra `.github/instructions/drizzle.instructions.md` e revise suas referências a outros arquivos de instruções.

> [!NOTE]
> Os arquivos de instruções orientam a geração de código no Copilot Chat, mas não as sugestões automáticas de conclusão.

## Criar uma branch

```bash
git checkout -b custom-instructions
```

## Aplicar o padrão atual

Abra `src/lib/publishers.ts` e peça ao agente Copilot que crie ou atualize o helper de acesso a dados. Em seguida, observe se a implementação usa TSDoc e comentários de cabeçalho.

## Adicionar uma nova regra

Em `.github/copilot-instructions.md`, adicione:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Salve o arquivo e execute novamente o mesmo prompt em uma conversa nova. Observe como o novo padrão passa a aparecer no código.

## Confirme e envie as alterações

```bash
git status
git add .github/copilot-instructions.md src/lib/publishers.ts
git commit -m "Add doc comment standards and publishers helper foundation"
git push -u origin custom-instructions
```

## Resumo e próximos passos

Você adicionou um padrão global de documentação e observou como ele influencia o código gerado.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
