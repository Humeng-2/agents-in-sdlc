---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Um agente personalizado é um assistente especializado definido por um arquivo Markdown em `.github/agents`. Ele pode codificar instruções, padrões e conhecimentos específicos da equipe.

Neste exercício, você revisará um agente de acessibilidade e o usará para implementar um modo de alto contraste.

## Revisar o agente

1. Abra `.github/agents/accessibility.md`.
2. Confira os campos `name` e `description` no frontmatter.
3. Revise as responsabilidades, as práticas de acessibilidade e os padrões comuns.

> [!CAUTION]
> Os campos `name` e `description` são obrigatórios.

## Criar uma branch

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

## Usar o agente

No seletor de agentes do Copilot Chat, escolha **Accessibility agent** e envie:

```plaintext
Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
```

Revise as alterações propostas e use **Keep** ou **Undo** conforme necessário.

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
