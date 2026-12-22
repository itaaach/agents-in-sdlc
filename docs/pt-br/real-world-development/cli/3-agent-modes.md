---
title: "Lição 3 - Modos do agente"
description: "Use os modos Plan e Autopilot do Copilot CLI para planejar e implementar um recurso da Tailspin Toys."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Nesta lição, você usará os modos Plan e Autopilot do Copilot CLI para transformar uma issue da Tailspin Toys em uma implementação revisada.

## Cenário

Escolha uma issue de filtragem ou paginação pronta no backlog do repositório. Use o modo Plan para explorar o projeto e construir um plano antes de alterar o código. Depois, use o modo Autopilot para implementar e verificar a solução.

## Criar um plano

Inicie uma nova conversa no branch de trabalho e peça ao agente que:

1. leia a issue;
2. identifique os arquivos relevantes;
3. proponha uma abordagem;
4. liste os casos de teste;
5. aguarde sua aprovação antes de editar.

Revise o plano e solicite ajustes antes de prosseguir.

## Implementar no modo Autopilot

Após aprovar o plano, peça ao agente que implemente as alterações, adicione testes e execute as verificações relevantes. Revise o diff com `/diff` e confirme que o comportamento da issue foi atendido.

## Resumo e próximos passos

Você separou planejamento e implementação, usando o modo mais adequado em cada etapa. Em seguida, configure instruções específicas do projeto.
