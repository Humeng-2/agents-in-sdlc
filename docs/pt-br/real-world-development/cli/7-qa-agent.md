---
title: "Lição 7 - Criar e usar um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos da issue, a skill quality-checks e o Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Nesta lição, você reunirá as verificações automatizadas e a validação no navegador em um agente personalizado de garantia da qualidade.

## Criar o perfil de QA

Peça ao agente padrão que crie `.github/agents/qa.agent.md` com este objetivo:

```plaintext
Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

Just create the profile for now so I can review it.
```

## Revisar o perfil

Inspecione o frontmatter e as instruções do agente. Confirme que ele:

- começa pelos requisitos da issue;
- segue as instruções do repositório;
- usa a skill `quality-checks`;
- usa o Playwright MCP;
- relata evidências;
- não altera a implementação sem aprovação;
- não confirma alterações nem abre pull requests.

## Executar o QA

1. Ative o agente com `/agent QA`.
2. Peça uma revisão:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Leia o relatório e aprove ou corrija o que não estiver pronto.

## Resumo e próximos passos

Você criou um papel especializado reutilizável para QA e o aplicou à funcionalidade de filtragem.
