---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Neste exercício, você monitorará o agente de acessibilidade em tempo real e orientará a sessão para adicionar um modo claro.

## Monitorar o progresso

No Copilot Chat, acompanhe as leituras de arquivos, chamadas de ferramentas e edições propostas. Para cada alteração:

- selecione **Keep** para aceitá-la;
- selecione **Undo** para revertê-la;
- use **Continue** ou **Allow** somente quando estiver confortável com o comando solicitado.

## Direcionar o agente

Na mesma conversa, peça:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

Revise todas as novas alterações e use o botão **Stop** se precisar encerrar uma direção indesejada.

## Revisar o conjunto de alterações

1. Abra o painel **Source Control**.
2. Confira os arquivos alterados.
3. Revise os atributos ARIA, a navegação pelo teclado, o HTML semântico e o uso do armazenamento local.
4. Confirme e publique as alterações na próxima lição.

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
