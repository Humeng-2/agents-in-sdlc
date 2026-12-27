---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Agentes personalizados são assistentes especializados definidos por arquivos Markdown em `.github/agents` ou em `~/.copilot/agents`.

## Revisar o agente de acessibilidade

1. Abra `.github/agents/accessibility.md`.
2. Confira os campos `name` e `description` no frontmatter.
3. Revise suas responsabilidades, práticas de acessibilidade e exemplos de código.

> [!CAUTION]
> Os campos `name` e `description` são obrigatórios.

## Criar e atribuir uma issue

Crie uma issue intitulada `Add high contrast mode to website` e use esta descrição:

```plaintext
We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
```

Atribua a issue ao agente personalizado **Accessibility**.

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
