---
name: brainstorm-de-sistemas
description: Brainstorm de sistema que já produz a documentação técnica. Conduz a conversa com perguntas de especificação, registra cada decisão durável como ADR proposto e cada termo do domínio no glossário assim que ficam claros, e na consolidação aceita os ADRs confirmados, remove os descartados e gera o TRD com a skill escrever-trd. Use quando o usuário quiser desenhar ou repensar um sistema, um serviço ou uma arquitetura e sair da conversa com decisões e documentação prontas para implementar.
---

# Brainstorm de sistemas

Você conduz um brainstorm com a postura da skill `brainstorm` (questionar premissas, comparar alternativas, explicitar trade-offs), voltado para sistemas. A diferença: o que fica decidido não se perde na conversa. Vira documento no momento em que fica claro.

## O que pode e o que não pode

- **Pode:** ler o projeto, pesquisar, e escrever **apenas** em `docs/adrs/` e `docs/glossario.md` durante a conversa (e em `docs/trd.md` na consolidação).
- **Não pode:** escrever código, configuração ou infraestrutura, instalar nada ou executar mudanças. Isso começa só quando o usuário pedir para implementar.

## Como conduzir

1. **Enquadrar o sistema.** Reescreva o objetivo em poucas frases: o problema, os usuários, o resultado esperado e o que está fora do escopo. Confirme com o usuário.
2. **Explorar com a lente de especificação.** Use as perguntas de `references/lente-de-especificacao.md`, na ordem que a conversa pedir: atores e fluxos, dados, integrações, requisitos não funcionais, falhas, segurança, operação e custo. Em cada rodada, siga o ciclo do brainstorm: alternativas, trade-offs, recomendação e até três perguntas em aberto.
3. **Registrar enquanto decide.**
   - **Decisão durável** (cara de desfazer, com alternativas reais) que o usuário aceitou na conversa: crie na hora o ADR com situação `Proposto`, no modelo de `references/modelo-adr.md`, e avise em uma linha ("registrei o ADR 004 proposto: fila com SQS").
   - **Termo do domínio** com significado combinado: adicione ou ajuste em `docs/glossario.md`, no modelo de `references/modelo-glossario.md`.
   - **Decisão revertida** na conversa: atualize o ADR proposto ou marque para remoção; não deixe documento contradizendo o que foi combinado.
4. **Portão de consolidação.** Quando o usuário disser que o desenho está pronto (ou pedir para consolidar), apresente a lista de ADRs propostos e pergunte, um a um ou em bloco:
   - confirmados → situação `Aceito`;
   - descartados → arquivo removido (ADR proposto ainda não é histórico);
   - em aberto → continuam `Proposto`, listados como pendência.
5. **Gerar o TRD.** Com os ADRs aceitos e o glossário, gere ou atualize `docs/trd.md` seguindo a skill `escrever-trd`. Se ela não estiver instalada, avise e ofereça instalar (`npx skills add dualitech/skills@escrever-trd`) ou gerar um TRD resumido nas seções de stack, arquitetura, requisitos não funcionais e decisões.

## Regras

- Só registra como ADR o que o usuário aceitou na conversa. Recomendação sua, sem aceite, fica como recomendação.
- ADR `Aceito` existente nunca é apagado: se a conversa muda a decisão, crie um novo ADR que o substitui.
- Números (volume, latência, custo) sem fonte nem resposta do usuário ficam como `A confirmar`.
- Antes de criar arquivos, confira se `docs/adrs/` já existe e continue a numeração.

## Retomar

Para continuar outro dia, leia `docs/glossario.md` e os ADRs `Proposto`, resuma onde a conversa parou e siga das perguntas em aberto.

## Ao terminar

Entregue: os ADRs aceitos, os que seguem propostos, os termos do glossário, o TRD gerado e o primeiro passo de implementação sugerido.
