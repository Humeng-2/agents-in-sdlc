---
title: "Lição 4 - Orientar o Copilot com instruções personalizadas"
description: "Explore instruções do repositório, adicione um padrão de documentação e aplique-o ao código da filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O contexto é essencial ao trabalhar com IA generativa. Arquivos de instruções descrevem não apenas o que você deseja, mas como o código deve ser estruturado.

Nesta lição, você vai:

- explorar instruções do repositório e instruções com escopo por caminho;
- atualizar o arquivo de instruções para exigir padrões de documentação;
- observar o impacto das instruções no código gerado.

## Arquivos de instruções

Há dois tipos principais:

- `.github/copilot-instructions.md`: orientações globais enviadas ao Copilot em todas as solicitações ao repositório;
- `.github/instructions/*.instructions.md`: orientações específicas por linguagem, tipo de arquivo ou tarefa.

## Explorar as instruções do projeto

1. Abra `.github/copilot-instructions.md` e revise os padrões do projeto.
2. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
3. Abra `.github/instructions/drizzle.instructions.md` e observe como ele referencia outras instruções e arquivos existentes.

## Atualizar o padrão do repositório

Em `.github/copilot-instructions.md`, adicione ao final da seção **Code formatting guidance**:

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

Depois, salve o arquivo.

## Aplicar a orientação atualizada

1. Saia da conversa atual com `/exit`.
2. Na branch `game-filters-cli`, retome a conversa:

   ```bash
   copilot --resume
   ```

3. Peça ao Copilot que atualize o código gerado para seguir a nova orientação.
4. Execute `/diff` e revise os comentários TSDoc gerados.

## Resumo e próximos passos

Você viu como o Copilot usa instruções do repositório e aplicou um novo padrão à implementação da filtragem.
