# Onde procurar cada informação no projeto

| Informação | Arquivos que costumam revelar |
|---|---|
| Linguagem e versão | `go.mod`, `package.json` (`engines`), `.nvmrc`, `.python-version`, `pyproject.toml`, `pom.xml`, `build.gradle`, `Cargo.toml`, `.tool-versions` |
| Frameworks e bibliotecas | Manifestos de dependência e arquivos de lock |
| Como roda | `Dockerfile`, `compose.yaml`, `Procfile`, `Makefile`, scripts em `package.json` |
| Banco e mensageria | `compose.yaml`, migrações (`migrations/`, `db/`), variáveis em `.env.example`, configuração da aplicação |
| Infraestrutura | `terraform/`, `*.tf`, `k8s/`, `helm/`, `kustomization.yaml`, `cdk.json`, `pulumi.*`, `wrangler.*` |
| CI/CD e ambientes | `.github/workflows/`, `.gitlab-ci.yml`, `environment:` nos jobs, nomes de branches |
| Observabilidade | Dependências de métricas e tracing, `prometheus.yml`, dashboards, configuração de logs |
| Padrões | `CONTRIBUTING.md`, `AGENTS.md`, `CLAUDE.md`, configuração de linter e formatador, `.editorconfig`, estrutura de pastas |
| Decisões já tomadas | `docs/adrs/`, `docs/decisions/`, histórico do Git em arquivos de arquitetura |
| Requisitos não funcionais | Raramente estão no código: SLOs, alertas, limites de recursos e testes de carga dão pistas, mas confirme com o usuário |

## Fora do projeto

- Versão estável atual e data de fim de suporte de cada tecnologia (site oficial ou endoflife.date).
- Limites, cotas e preços dos serviços externos usados (página oficial, com a data da consulta).

Cite a fonte e a data de cada informação externa no TRD.
