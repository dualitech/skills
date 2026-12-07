---
name: escrever-trd
description: Cria e mantém o TRD (Technical Requirements Document) do projeto em docs/trd.md - o documento técnico global, único e versionado, com stack, arquitetura, requisitos não funcionais, dependências externas, padrões e decisões globais - e registra decisões técnicas duráveis como ADRs em docs/adrs/. Deduz o máximo do próprio projeto, confere versões e fontes externas e só pergunta o que não dá para descobrir. Use quando o usuário pedir para documentar a arquitetura ou a stack, criar ou atualizar o TRD, registrar uma decisão técnica (ADR), ou quando um agente precisar de contexto técnico do projeto e o TRD não existir.
---

# Escrever TRD

O TRD é o contexto técnico que pessoas e agentes leem antes de planejar ou implementar. Sem ele, cada plano redescobre a stack e pode contradizer decisões já tomadas.

## O que entra e o que não entra

| Documento | Conteúdo | Onde |
|---|---|---|
| TRD | O que é global e estável: stack, arquitetura, requisitos não funcionais, dependências externas, padrões, índice das decisões globais | `docs/trd.md` |
| ADR | Uma decisão técnica durável, com contexto, alternativas e consequências | `docs/adrs/NNN-titulo.md` |
| Requisito de funcionalidade | O que uma funcionalidade específica deve fazer | Fora do TRD (PRD, issue ou especificação da funcionalidade) |

Se um item vale só para uma funcionalidade, não entra no TRD. Se uma decisão foi tomada com alternativas reais e é cara de desfazer, vira ADR.

## Modos

### Criar ou atualizar o TRD

1. **Analisar o projeto** antes de perguntar. Leia o que revela a stack e a arquitetura (veja `references/onde-procurar.md`): manifestos de dependência, Dockerfile, Compose, workflows de CI, IaC, configuração, README, ADRs existentes.
2. **Conferir fora do projeto** o que precisa de fonte: versão estável e fim de suporte das tecnologias usadas, limites e preços de serviços externos. Cite a fonte e a data.
3. **Montar o rascunho** no modelo de `references/modelo-trd.md`. Cada afirmação deduzida indica de onde veio (arquivo ou fonte). O que não foi possível descobrir fica marcado como `A confirmar`.
4. **Entrevistar só sobre as lacunas:** uma lista curta de perguntas, agrupadas, sobre os itens `A confirmar` que mais importam (por exemplo, metas de disponibilidade e latência, volume esperado, restrições de custo ou de conformidade).
5. **Gravar** `docs/trd.md` com as respostas. Na atualização, preserve o que continua válido, mostre o que mudou e registre a mudança no histórico do documento.

### Decisão (ADR)

Quando o usuário tomar ou pedir para registrar uma decisão técnica durável:

1. Crie `docs/adrs/NNN-titulo-em-minusculas.md` com o próximo número livre, no modelo de `references/modelo-adr.md`.
2. Preencha contexto, alternativas consideradas (pelo menos duas), decisão e consequências (boas e ruins).
3. Atualize a seção **Decisões globais** do TRD com uma linha apontando para o ADR.
4. Se o ADR substituir outro, marque o antigo como `Substituído por NNN` e mantenha o arquivo. ADR aceito não é apagado.

## Regras

- O TRD descreve o que **é**, não o que se deseja. Planos futuros ficam marcados como tal ou vão para um ADR proposto.
- Nada de inventar números (disponibilidade, latência, volume). Sem fonte ou resposta do usuário, fica `A confirmar`.
- Mantenha o documento curto: uma pessoa nova deve entender o projeto em poucos minutos. Detalhe longo vai para um ADR ou para a documentação do componente.
- Não altere código nem configuração; esta skill só escreve em `docs/trd.md` e `docs/adrs/`.
- Para que outros agentes usem o TRD, sugira citá-lo no arquivo de contexto do projeto (`AGENTS.md` ou `CLAUDE.md`).

## Ao terminar

Informe: o que foi criado ou alterado, o que foi deduzido e de onde, o que ficou `A confirmar` e quais ADRs foram criados.
