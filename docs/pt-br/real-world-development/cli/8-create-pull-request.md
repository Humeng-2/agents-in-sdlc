---
title: "Lição 8 - Criar e mesclar o PR da funcionalidade"
description: "Revise a filtragem, as instruções, a skill, o perfil de QA e os testes; depois crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Sua implementação da filtragem, as atualizações de instruções, a skill, o perfil de QA e os testes estão na mesma branch. Agora você criará um pull request e usará o Agent Merge.

## Agent Merge

O **Agent Merge** monitora o merge do pull request e pode corrigir verificações de CI com falha, responder a comentários de revisão e realizar rebase. Ele pode habilitar o merge automático quando o repositório permitir.

> [!IMPORTANT]
> O Agent Merge não ignora aprovações obrigatórias, proteção de branch, filas de merge ou configurações de repositório.

## Criar e gerenciar o PR

1. Abra o diálogo de agentes com `/agent`.
2. Selecione **Default**.
3. Crie o PR com `/pr create`.
4. Ative o Agent Merge com `/pr agentmerge`.
5. Aguarde o resultado da integração contínua.
6. Confirme manualmente o resultado se o Agent Merge estiver bloqueado pelas regras do repositório.

## Resumo e próximos passos

Você criou o PR da funcionalidade e configurou o Agent Merge após revisar a implementação e as evidências de validação.
