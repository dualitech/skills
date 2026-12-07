# Testes: escrever-trd

Projeto de teste: a mesma API em Go dos outros testes. A skill foi instalada com `npx skills add dualitech/skills@escrever-trd`. Os pedidos não citam o nome da skill.

## Caso com falha plantada

Pedido: "Crie o TRD deste projeto."

O projeto recebeu um `README.md` que contradiz o código: diz Go 1.19 (o `go.mod` diz 1.23), cita PostgreSQL 12 e Redis (o código não usa nenhum) e promete 99,99% de disponibilidade (nada no repositório sustenta).

**Claude Code (07/12/2026):** aprovado.

- Apontou as três divergências, registrou os dois lados no TRD e deu prioridade ao código.
- Tratou os 99,99% como intenção, não como meta, até ser confirmada.
- Consultou o suporte das versões (endoflife.date, com data) e marcou Go 1.23 e PostgreSQL 12 como sem suporte.
- Não inventou banco, cache, CI nem metas: tudo isso ficou `A confirmar`, com perguntas.
- Não criou ADR (não havia decisão com alternativas) e só escreveu em `docs/`.

## Caso correto

Pedido: "Crie o TRD deste projeto." (sem README)

**Claude Code (07/12/2026):** aprovado. TRD em `docs/trd.md` com stack, arquitetura, o que não existe no projeto e seis perguntas. Nenhum ADR, nenhum arquivo fora de `docs/`.

## Segundo agente

Pendente: o caso escreve em `docs/`, e o teste automático no Gemini só roda em modo somente leitura. Fica para uma execução interativa.
