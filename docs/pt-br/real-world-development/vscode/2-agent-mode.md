---
title: "Exercício 2 - Adicionar funcionalidades com o modo agente"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Neste exercício, você usará o modo agente do Copilot no VS Code para implementar a filtragem por categoria e editora em vários arquivos.

## Cenário

À medida que o catálogo cresce, os usuários precisam filtrar os jogos. Você já criou um helper de editoras e agora implementará o restante da camada de dados, da interface e dos testes.

## Executar o site

Crie uma branch e inicie o servidor:

```bash
git checkout main
git pull
git checkout -b filtering-vscode
npm run dev
```

Abra `http://localhost:4321` no navegador.

## Consultar o backlog

No Copilot Chat, selecione o modo **Agent**, escolha um modelo e peça:

```plaintext
Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
```

## Revisar as instruções da interface

Abra `.github/instructions/ui.instructions.md` e revise a arquitetura, os princípios de design e as instruções para Astro, Tailwind CSS e Drizzle.

## Implementar a filtragem

Adicione o arquivo de instruções de UI ao contexto e peça ao agente:

```plaintext
Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
```

Revise os arquivos alterados, execute os testes e confirme a funcionalidade no navegador.

> [!CAUTION]
> Sempre revise o código gerado por ferramentas de IA antes de aceitá-lo.

## Resumo e próximos passos

Você viu o modo agente explorar o projeto, alterar a camada de dados e a interface e executar testes.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
