---
nome: pipeline-github-actions
categoria: devops
resumo: Escreve, revisa e leva ao verde pipelines do GitHub Actions, do YAML até a verificação do que a pipeline entregou, sem expor secrets.
relacionadas: [praticas-docker, praticas-kubernetes]
---

## Quando usar

Sempre que você for criar, revisar, depurar ou fazer passar um workflow do GitHub Actions: CI de aplicação, publicação de imagem, provisionamento com Terraform, deploy.

## Como funciona

Tem três modos:

- **Escrever:** aplica as boas práticas no YAML: permissions mínimas, OIDC sem chaves estáticas, actions fixadas por SHA, concurrency, cache, timeouts, reuso e proteção contra injeção de comandos.
- **Revisar:** não altera nada. Classifica os achados em bloqueia, importante e sugestão, e faz a triagem de vulnerabilidades apontadas por scanners como o Trivy. Para cada achado crítico, a triagem verifica se ele está na imagem final e se a aplicação usa o código afetado, antes de qualquer classificação como falso positivo.
- **Levar ao verde:** conduz o ciclo completo:
  1. **Preflight:** confere o acesso ao repositório, os secrets existentes e as dependências externas.
  2. **Secrets:** cria os secrets a partir de um `.env` sem que os valores apareçam.
  3. **Disparo em etapas:** Pull Request, merge e depois `main` ou disparo manual.
  4. **Acompanhamento** do run.
  5. **Leitura do log de falha.**
  6. **Correção e nova execução**, uma mudança por vez.
  7. **Verificação** do que foi entregue.

Antes de criar secrets, fazer push, abrir ou fazer merge de PR, disparar workflows ou publicar algo, a skill mostra o que vai fazer e espera a sua confirmação.

## Estrutura

```
pipeline-github-actions/
├── SKILL.md                         # modos, convenções, ações que exigem confirmação e regras
└── references/
    ├── boas-praticas-yaml.md        # esqueleto de CI, permissions, OIDC, injeção, reuso e checklist
    ├── ciclo-ate-o-verde.md         # preflight, disparo em etapas, leitura de log e verificação final
    ├── secrets-e-variaveis.md       # secret × variable, criação a partir do .env sem vazar valores
    ├── catalogo-de-falhas.md        # sintomas comuns, causa provável e como confirmar
    └── revisao-e-triagem.md         # revisão por gravidade e triagem de vulnerabilidades
```

## Pré-requisitos

- GitHub CLI (`gh`) autenticado, com acesso ao repositório.
- Para nuvem: o papel de OIDC criado no provedor (por exemplo, na AWS).

## Exemplos de uso

- "Crie uma pipeline que testa, varre e publica a imagem no ECR com OIDC."
- "Revise o .github/workflows/ci.yml."
- "O Trivy apontou 12 vulnerabilidades. Quais importam?"
- "Leve esta pipeline até o verde."

## Limitações

- Depende do GitHub Actions e do GitHub CLI. Outros sistemas de CI estão fora do escopo.
- Não cria recursos na nuvem (papéis de OIDC, registros). Aponta o que falta e como criar.
- Escrita no formato aberto de skills (`SKILL.md`), usado pelo Claude Code e por outros agentes. Os resultados variam conforme o modelo.
