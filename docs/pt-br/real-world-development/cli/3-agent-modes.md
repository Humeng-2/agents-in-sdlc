---
title: "Lição 3 - Modos do agente: Plan e Autopilot"
description: "Use o Plan para concordar com uma abordagem, o Autopilot para implementar a filtragem a partir de uma issue e o modo Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Nesta lição, você seguirá um fluxo típico orientado por agentes: partir de uma issue, definir o plano, implementar a funcionalidade, validar o código e abrir um pull request.

## Cenário

O catálogo do Tailspin Toys está crescendo e os visitantes precisam filtrar jogos por categoria e editora. Use o modo Plan para definir as decisões e o modo Autopilot para implementar uma solução limitada.

## Modos de conversa

- **Interactive**: você e o agente trabalham juntos e revisam as alterações antes de seguir.
- **Plan**: o agente cria um plano sem editar os arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, grava código, executa testes e continua até concluir a tarefa.

## Começar a partir da issue

1. Volte ao seu Codespace e confirme que o PR de avaliações por estrelas foi mesclado.
2. Abra o Copilot CLI e crie uma branch:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   copilot --yolo
   ```

3. Pressione <kbd>Tab</kbd> duas vezes para abrir a aba **Issues**.
4. Selecione a issue **Allow users to filter games by category and publisher** e adicione-a ao prompt.

## Planejar a funcionalidade

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> até entrar no modo Plan.
2. Solicite:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Revise as decisões do plano e peça ajustes quando necessário.

## Aprovar o Autopilot

Depois de revisar o plano, selecione **Accept plan and build on autopilot (recommended)**. Confirme que o modo exibido é **Autopilot** e acompanhe a implementação e os testes.

## Revisar e verificar

Volte ao modo Interactive, execute `/diff`, compare o resultado com a issue e revise as verificações do projeto. Em seguida, peça ao Copilot que corrija eventuais falhas.

## Resumo e próximos passos

Você usou diferentes modos de conversa para planejar, implementar e revisar uma funcionalidade. Em seguida, explore como orientar o agente com instruções personalizadas.
