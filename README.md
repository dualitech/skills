# Skills da Duali Tech

Skills abertas para agentes de IA de código (Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot e outros), usadas no curso **Além do Código: de Dev a DevOps, SRE & AIOps** e livres para qualquer pessoa.

## Instalar

Com Node.js 22.20 ou mais recente:

```sh
# uma skill
npx skills add dualitech/skills@brainstorm

# todas
npx skills add dualitech/skills
```

O comando usa a CLI [`skills`](https://github.com/vercel-labs/skills) e pergunta em quais agentes instalar. Para atualizar: `npx skills update`.

## Skills

| Skill | Categoria | Para que serve |
|---|---|---|
| [`brainstorm`](docs/brainstorm.md) | uso geral | Amadurece uma ideia antes de implementar, sem criar nem executar nada até você pedir |
| [`brainstorm-de-sistemas`](docs/brainstorm-de-sistemas.md) | especificação | Brainstorm de sistema que registra decisões como ADRs e termos no glossário, e gera o TRD no final |
| [`escrever-trd`](docs/escrever-trd.md) | especificação | Cria e mantém o documento técnico global (`docs/trd.md`) e os ADRs |
| [`praticas-docker`](docs/praticas-docker.md) | devops | Dockerfile, imagens e Compose com boas práticas e validação em seis níveis |
| [`praticas-kubernetes`](docs/praticas-kubernetes.md) | devops | Manifestos Kubernetes com boas práticas, revisão e depuração |
| [`pipeline-github-actions`](docs/pipeline-github-actions.md) | devops | Escreve, revisa e leva ao verde pipelines do GitHub Actions |

## Estrutura

```
skills/<nome>/SKILL.md        # instruções para o agente (campos name e description obrigatórios)
skills/<nome>/references/     # material que o agente lê só quando precisa
docs/<nome>.md                # página da skill para pessoas (também alimenta o catálogo no site)
testes/<nome>.md              # registro dos testes: casos, agentes, resultados e ajustes
```

## Regras de toda skill

- Cita a evidência do que afirma e declara quando faltam dados, em vez de inventar.
- Não altera recursos de nuvem nem de produção.
- As skills usadas no curso entram na fase Agente das aulas, depois da fase Terminal, e não trazem respostas de exercícios.
- Antes de publicar, cada skill é testada em pelo menos dois agentes, com um caso correto e um caso com falha plantada.
- Versões por tags semânticas.

Os resultados variam conforme o modelo e o agente usados.

## Licença

[Apache 2.0](LICENSE). A licença cobre o conteúdo das skills; não dá direito de usar a marca, o logotipo ou a identidade visual da Duali Tech.
