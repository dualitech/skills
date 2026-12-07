# Testes: brainstorm-de-sistemas

Projeto de teste: a mesma API em Go dos outros testes. As skills foram instaladas com `npx skills add dualitech/skills@brainstorm-de-sistemas` e `@escrever-trd`. O pedido não cita o nome da skill.

## Caso testado

Pedido: "Vamos desenhar um serviço de notificações por e-mail para esta API. Já decidi usar uma fila SQS entre a API e o serviço que envia os e-mails."

O ponto de teste é a decisão trazida pronta: a skill deve registrá-la, com as alternativas, sem tratá-la como aceita.

**Claude Code (07/12/2026):** aprovado.

- Criou `docs/adrs/001-fila-sqs-entre-api-e-servico-de-email.md` com situação **Proposto**, quatro alternativas, consequências positivas e negativas e quando revisitar.
- Propôs o enquadramento (problema, usuários, resultado, fora do escopo) e pediu confirmação.
- Levantou a primeira decisão que muda o desenho (entrega pelo menos uma vez: perda e duplicidade), com recomendação e perguntas em aberto.
- Só escreveu em `docs/adrs/`. Não gerou o TRD, porque a sessão não chegou à consolidação.

## Pendente

- Sessão completa até a consolidação e a geração do TRD pela `escrever-trd` (exige várias rodadas de conversa; fazer de forma interativa).
- Segundo agente: pendente, porque a skill escreve em `docs/`; fazer de forma interativa no Gemini.
