---
title: "Lição 2 - Adicionar avaliações por estrelas: uma vitória rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cartões dos jogos, revise-a em um navegador encaminhado e faça o merge como seu primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e tentou uma conversa, é hora de fazer sua primeira alteração no projeto. Ela será pequena: os jogos já têm uma avaliação por estrelas em seus dados, mas os cartões da página inicial ainda não a exibem. Peça ao agente que apresente essa avaliação, revise a alteração e faça o merge como seu primeiro pull request.

Neste curso, você vai:

- iniciar uma conversa focada no Copilot em uma branch de recurso;
- pedir ao agente que faça uma pequena alteração no projeto;
- revisar a alteração com `/diff`;
- executar o aplicativo para confirmar a alteração em um navegador encaminhado;
- abrir e fazer o merge do seu primeiro pull request.

## Cenário

Cada jogo no Tailspin Toys pode ter uma avaliação por estrelas, que já aparece na página de detalhes. Os cartões da página inicial mostram apenas o título, a categoria, a editora e a descrição. Como aquecimento, peça ao agente que mostre a avaliação existente em cada cartão.

## Iniciar uma conversa e solicitar a alteração

1. Volte ao seu Codespace.
2. Inicie o Copilot com `copilot --yolo`.
3. Garanta uma nova sessão com `/new` e pressione <kbd>Enter</kbd>.
4. Use o seguinte prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## Revisar a alteração

1. Digite `/diff` e inspecione todos os arquivos alterados.
2. Confirme que o cartão mostra a avaliação numérica quando ela existe e `No rating yet` quando `starRating` é `null`.
3. Confirme que os testes cobrem os dois estados.
4. Revise os resultados das verificações e peça ao Copilot que corrija eventuais falhas.

> [!NOTE]
> Como o Copilot, assim como todas as ferramentas de IA generativa, é probabilístico, o código exato pode variar. Revise o comportamento em vez de esperar uma implementação específica.

## Abrir e mesclar o primeiro pull request

1. Peça ao agente padrão que confirme a alteração.
2. Digite `/pr create` para enviar o commit e criar o PR.
3. Revise os arquivos alterados e as verificações.
4. Se estiver pronto, selecione **Merge pull request** e confirme o merge.
5. Use `/exit` para sair do Copilot CLI e atualize a branch `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximos passos

Parabéns! Você fez sua primeira alteração com o GitHub Copilot CLI, revisou o comportamento em um navegador encaminhado e fez o merge da alteração.

[próxima-lição]: ../3-agent-modes/
