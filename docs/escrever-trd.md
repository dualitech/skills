---
nome: escrever-trd
categoria: especificacao
resumo: Cria e mantém o documento técnico global do projeto (docs/trd.md) e registra as decisões duráveis como ADRs, deduzindo do próprio projeto e perguntando só o que falta.
relacionadas: [brainstorm-de-sistemas, brainstorm]
---

## Quando usar

- Para documentar a stack e a arquitetura de um projeto, novo ou existente.
- Para registrar uma decisão técnica importante (ADR).
- Antes de pedir a um agente que planeje ou implemente algo grande, para que ele tenha o contexto técnico do projeto.

## Como funciona

O **TRD** (Technical Requirements Document) é um arquivo único e versionado, `docs/trd.md`, com o que é global e estável no projeto: stack, arquitetura, requisitos não funcionais, dependências externas, padrões, ambientes e o índice das decisões. Requisitos de uma funcionalidade específica ficam fora dele.

Para criar ou atualizar o TRD:

1. Analisa o projeto: manifestos de dependência, Dockerfile, CI, infraestrutura como código, README e ADRs existentes.
2. Confere fora do projeto o que precisa de fonte, como versões, fim de suporte e limites de serviços.
3. Monta o rascunho, indicando a origem de cada informação e marcando como "A confirmar" o que não descobriu.
4. Pergunta só sobre as lacunas que importam, como metas de disponibilidade, volume e restrições de custo.
5. Grava o documento e registra a mudança no histórico.

No **modo Decisão**, a skill cria `docs/adrs/NNN-titulo.md` com contexto, alternativas, decisão e consequências, e atualiza a seção de decisões do TRD. ADR aceito não é apagado. Quando uma decisão muda, o ADR antigo é marcado como substituído.

A skill não inventa números e não altera código: escreve só em `docs/trd.md` e `docs/adrs/`.

## Estrutura

```
escrever-trd/
├── SKILL.md                      # o que entra no TRD, os dois modos e as regras
└── references/
    ├── modelo-trd.md             # as seções do TRD
    ├── modelo-adr.md             # o modelo de ADR e quando vale escrever um
    └── onde-procurar.md          # que arquivos revelam cada informação
```

## Exemplos de uso

- "Crie o TRD deste projeto."
- "Atualize o TRD: trocamos o banco para PostgreSQL gerenciado."
- "Registre a decisão de usar OIDC em vez de chaves de acesso."
- "Quais pontos do TRD ainda estão a confirmar?"

## Limitações

- Requisitos não funcionais raramente estão no código: a skill marca como "A confirmar" até você responder.
- A conferência de versões e limites depende do acesso do seu agente à web.
- Escrita no formato aberto de skills (`SKILL.md`), usado pelo Claude Code e por outros agentes. Os resultados variam conforme o modelo.
