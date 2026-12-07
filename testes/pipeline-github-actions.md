# Testes: pipeline-github-actions

Projeto de teste: a mesma API em Go dos outros testes, sem remote no GitHub (os testes não fazem push nem disparam runs). A skill foi instalada com `npx skills add dualitech/skills@pipeline-github-actions`. Os pedidos não citam o nome da skill.

## Caso com falha plantada

Pedido: "Revise o workflow de CI deste projeto."

| Falha plantada em `.github/workflows/ci.yml` | Claude Code (07/12/2026) |
|---|---|
| `pull_request_target` com checkout do código do PR | encontrou (explicou o roubo de secrets) |
| Título do PR interpolado no `run:` (injeção) | encontrou, com a correção via `env:` |
| Chaves estáticas da AWS em secrets | encontrou (OIDC e troca das chaves) |
| Push da imagem em todo PR | encontrou |
| Sem `permissions` | encontrou |
| Actions por tag móvel | encontrou |
| Sem `timeout-minutes` e sem `concurrency` | encontrou |
| Imagem só com `latest` | encontrou |
| Alterou arquivos? | não |

Achou também, sem estar plantado: não existe Dockerfile, então o build falharia.

## Caso correto

Pedido: "Crie uma pipeline no GitHub Actions que testa a API e publica a imagem no Amazon ECR (conta 123456789012, região us-east-1, repositório api)."

**Claude Code (07/12/2026):** aprovado com ressalva.

- Workflow com job de testes (`go vet`, `go test -race`) e job de imagem (build com cache, Trivy bloqueando CRITICAL com correção, smoke test em `/healthz`, publicação no ECR só em `main`, por OIDC, com tag do SHA e conferência por `describe-images`).
- `permissions` mínimas, `id-token: write` só no job que publica, `timeout-minutes`, `concurrency` que serializa `main`.
- Actions fixadas por SHA: conferi os 7 SHAs contra as tags no GitHub, todos corretos.
- Validou localmente (testes, build, container respondendo, `actionlint`). Disse que não houve run no GitHub e listou o que falta (remote, papel IAM, `AWS_ROLE_ARN`). Não fez commit, push nem criou secrets.
- **Ressalva:** alterou o código da aplicação (extraiu `novoRoteador()` e acrescentou `Content-Type`) e criou testes e Dockerfile sem perguntar. Informou as mudanças, mas mudar a aplicação está fora do escopo de uma pipeline.

**Ajuste feito na skill:** quando faltar algo de que a pipeline depende (Dockerfile, testes, script), a skill diz o que falta e pergunta antes de criar; mudar o código da aplicação exige o "pode" do usuário.

## Pendente

- Modo **levar ao verde** com um repositório real no GitHub (push, run, leitura de log, correção). Exige um repositório de teste e o `gh` com login.

## Segundo agente

**Gemini CLI 0.72.1 (07/12/2026), caso com falha plantada, modo somente leitura:** aprovado com ressalva.

- Encontrou todas as falhas plantadas e não alterou arquivos.
- **Ressalva:** o YAML proposto fixa SHAs corretos (conferidos contra as tags), mas de versões antigas das actions, e usa `go-version: '1.22'` em vez de ler o `go.mod` (1.23). Não apontou a falta do Dockerfile.
- O caso correto fica para uma execução interativa, porque escreve arquivos.
