---
nome: brainstorm
categoria: uso-geral
resumo: Amadurece uma ideia antes de implementar. Pesquisa, questiona premissas, compara alternativas e recomenda um caminho, sem criar nem executar nada até você pedir.
relacionadas: [brainstorm-de-sistemas, escrever-trd]
---

## Quando usar

Antes de começar uma funcionalidade, um sistema, uma skill ou um novo fluxo de trabalho que ainda está só na cabeça. Também serve para revisar uma decisão já tomada com outros olhos.

O valor está em questionar o que você já pensa, não em confirmar.

## Como funciona

Cada rodada segue o mesmo ciclo:

1. Reescreve a ideia para confirmar o entendimento.
2. Levanta o que já existe, no projeto e fora dele, separando fato de suposição.
3. Testa as premissas que a ideia assume.
4. Compara pelo menos duas alternativas, além de "não fazer".
5. Mostra os trade-offs numa tabela.
6. Recomenda um caminho e diz o que mudaria a recomendação.
7. Termina com até três perguntas em aberto.

Enquanto o modo está ativo, o agente só lê e pesquisa. Nada é criado, instalado ou executado até você pedir de forma explícita, por exemplo: "pode implementar".

Quando você pede para implementar, o agente entrega um resumo de saída: decisão, o que ficou fora do escopo, riscos aceitos e o primeiro passo.

## Estrutura

```
brainstorm/
├── SKILL.md                         # o modo, as etapas, a postura e o formato da rodada
└── references/
    └── perguntas-por-area.md        # perguntas para produto, sistema, skill/agente e processo
```

## Salvar e retomar

Peça "salve este brainstorm" e o agente grava o estado em `docs/brainstorms/AAAA-MM-DD-<assunto>.md`. Para continuar outro dia, cite o arquivo: o agente resume onde parou e segue da primeira pergunta em aberto.

## Exemplos de uso

- "Quero adicionar login social no meu app. Vamos fazer um brainstorm antes."
- "Estou pensando em trocar o banco de dados por um gerenciado. Me ajude a avaliar."
- "Tenho uma ideia de skill para revisar Terraform. Vale a pena?"
- "Retome o brainstorm de `docs/brainstorms/2026-12-07-cache.md`."

## Limitações

- A pesquisa depende das ferramentas de busca do seu agente. Sem acesso à web, o agente trabalha só com o projeto e com o que você contar.
- O agente não sabe o que só você sabe (orçamento, prazo, política da empresa). Responda as perguntas em aberto para a recomendação melhorar.
- Escrita no formato aberto de skills (`SKILL.md`), usado pelo Claude Code e por outros agentes. Os resultados variam conforme o modelo.
