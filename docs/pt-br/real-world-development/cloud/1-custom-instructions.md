---
title: "Exercício 1 - Instruções personalizadas (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Copilot cloud agent →][next-lesson]

Neste exercício, você adicionará uma regra global ao repositório para que o Copilot cloud agent aplique padrões de documentação em seus pull requests.

## Criar uma branch

```bash
git checkout -b custom-instructions-cloud
```

## Explorar as instruções

Abra `.github/copilot-instructions.md` e a pasta `.github/instructions`. Observe os padrões de TypeScript, TSDoc, testes e estrutura do projeto.

## Adicionar o padrão

Em `.github/copilot-instructions.md`, adicione à seção **Code formatting requirements**:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Salve o arquivo.

## Confirmar e mesclar

```bash
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

Abra um pull request da branch `custom-instructions-cloud` para `main` e faça o merge. Depois, o cloud agent lerá essas instruções ao trabalhar em issues direcionadas à branch principal.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
