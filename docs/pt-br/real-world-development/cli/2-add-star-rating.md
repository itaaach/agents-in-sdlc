---
title: "Lição 2 - Adicionar avaliações por estrelas: uma conquista rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cartões dos jogos, revisá-la em um navegador encaminhado e mesclá-la como seu primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e tentou uma conversa, é hora de fazer sua primeira alteração no projeto. Ela será pequena: os jogos já têm uma avaliação por estrelas nos dados, mas os cartões da página inicial ainda não a exibem. Solicite ao agente que mostre essa avaliação, revise a alteração e mescle-a como seu primeiro pull request.

## Cenário

Cada jogo da Tailspin Toys pode ter uma avaliação por estrelas, que já aparece na página de detalhes do jogo. Porém, os cartões da página inicial mostram apenas o título, a categoria, o editor e a descrição. Como aquecimento, peça ao agente que exiba a avaliação existente em cada cartão.

## Iniciar uma conversa

Retorne ao seu Codespace e abra o terminal. Se necessário, inicie uma sessão nova com o comando `copilot --yolo` e use `/new`.

Solicite a alteração:

```plaintext
Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
```

## Revisar as alterações

1. Digite `/diff` e inspecione cada arquivo alterado.
2. Confirme que o cartão exibe a avaliação numérica quando ela existir e `No rating yet` quando `starRating` for `null`.
3. Confirme que os testes abrangem os dois estados.
4. Revise os resultados das verificações executadas pelo Copilot e solicite correções para eventuais falhas.

## Abrir e mesclar o pull request

Use `/pr create` para criar o pull request. Após revisar os arquivos e as verificações, selecione **Merge pull request** e confirme a mesclagem.

Atualize sua branch `main`:

```bash
git checkout main
git pull
```

## Resumo e próximos passos

Você fez sua primeira alteração com o GitHub Copilot CLI e mesclou-a em um pull request. Em seguida, use o modo Plan e o modo Autopilot para criar um recurso maior.
