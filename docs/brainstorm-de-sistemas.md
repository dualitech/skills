---
nome: brainstorm-de-sistemas
categoria: especificacao
resumo: Brainstorm de sistema que já sai com a documentação técnica, registrando decisões como ADRs e termos no glossário durante a conversa e gerando o TRD no final.
relacionadas: [brainstorm, escrever-trd]
---

## Quando usar

Para desenhar ou repensar um sistema, um serviço ou uma arquitetura e sair da conversa com as decisões e a documentação prontas para implementar.

Para ideias que não são sistemas, como uma funcionalidade pequena, um processo ou uma skill, use a `brainstorm`.

## Como funciona

Segue a postura da `brainstorm` (questionar premissas, comparar alternativas, explicitar trade-offs), com perguntas de especificação sobre atores, dados, integrações, requisitos não funcionais, falhas, segurança, operação e custo.

O que é decidido vira documento na hora:

- **Decisão durável aceita na conversa:** vira ADR com situação "Proposto", em `docs/adrs/`.
- **Termo do domínio combinado:** entra no glossário, em `docs/glossario.md`.
- **Decisão revertida:** o ADR proposto é atualizado, para nenhum documento contradizer a conversa.

No **portão de consolidação**, você confirma os ADRs propostos. Os confirmados passam a "Aceito", os descartados são removidos e os em aberto continuam como pendência. Depois, a skill gera o TRD com a `escrever-trd`.

Durante a conversa, a skill escreve só nesses documentos. Código, configuração e infraestrutura ficam para quando você pedir para implementar.

## Estrutura

```
brainstorm-de-sistemas/
├── SKILL.md                         # o que pode escrever, o ciclo, o portão de consolidação e as regras
└── references/
    ├── lente-de-especificacao.md    # perguntas por tema para transformar a ideia em decisões
    ├── modelo-adr.md                # o modelo de ADR (o mesmo da escrever-trd)
    └── modelo-glossario.md          # o modelo do glossário
```

## Pré-requisitos

Instale também a `escrever-trd` para a geração do TRD:

```sh
npx skills add dualitech/skills@escrever-trd
```

Sem ela, a skill avisa e oferece um TRD resumido.

## Exemplos de uso

- "Vamos desenhar o serviço de pagamentos com brainstorm de sistemas."
- "Quero repensar a arquitetura de notificações antes de reescrever."
- "Consolide o brainstorm: confirme os ADRs e gere o TRD."
- "Retome o desenho de sistema de ontem."

## Limitações

- Só registra como ADR o que você aceitou na conversa. As recomendações da skill não viram decisão sozinhas.
- Números sem fonte, como volume, latência e custo, ficam como "A confirmar".
- Escrita no formato aberto de skills (`SKILL.md`), usado pelo Claude Code e por outros agentes. Os resultados variam conforme o modelo.
