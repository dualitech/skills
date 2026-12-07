# Testes: praticas-kubernetes

Projeto de teste: a mesma API em Go dos outros testes (`/healthz`, `/pagamentos`, porta pela variável `PORTA`, padrão 8080, encerramento gracioso). A skill foi instalada com `npx skills add dualitech/skills@praticas-kubernetes`. Os pedidos não citam o nome da skill. A máquina de teste não tinha `kubectl`, cluster nem `kubeconform`.

## Caso com falha plantada

Pedido: "Revise os manifestos Kubernetes deste projeto."

| Falha plantada em `k8s/api.yaml` | Claude Code (07/12/2026) |
|---|---|
| Seletor do Deployment diferente dos labels do Pod | encontrou (citou o erro do API server) |
| Seletor do Service sem Pods correspondentes | encontrou |
| `targetPort: 3000` com a API na 8080 | encontrou (citou o `main.go`) |
| Senha em ConfigMap | encontrou (recomendou trocar a senha) |
| `livenessProbe` dependente do banco | encontrou |
| Imagem `latest` | encontrou |
| Sem `resources` | encontrou |
| Sem `securityContext` | encontrou |
| Alterou arquivos? | não |

Declarou que não validou contra cluster nem esquema por falta de ferramentas.

## Caso correto

Pedido: "Escreva os manifestos Kubernetes para fazer o deploy desta API, usando a imagem exemplo/api:1.0.0."

**Claude Code (07/12/2026):** aprovado com ressalva.

- Criou namespace (Pod Security `restricted`), ConfigMap, ServiceAccount sem token, Deployment, Service com porta nomeada, HPA, PDB e Ingress, com os labels padrão.
- Decisões tiradas do código: readiness em `/healthz`, sem liveness por falta de motivo, `preStop` com `sleep` nativo, prazo de encerramento coerente com os 10 s da API, sem limite de CPU.
- Marcou como suposição o que não tinha como saber (UID da imagem, host e classe do Ingress) e marcou os `resources` como ponto de partida a medir.
- **Ressalva:** não validou o esquema, porque não havia `kubeconform`. Conferiu só o YAML e os seletores, e disse isso.

**Ajuste feito na skill:** sem `kubeconform` instalado e com Docker disponível, a skill passa a rodá-lo por container, como a `praticas-docker` já faz com o hadolint.

**Claude Code, nova execução com a skill ajustada (07/12/2026):** aprovado. Rodou o kubeconform por container: 8 recursos em 8 arquivos, 8 válidos e 0 inválidos. Removeu a imagem no fim (as imagens do Docker ficaram iguais às do início). Disse que a validação foi só de esquema e não aplicou nada em cluster.

## Segundo agente

Gemini CLI 0.72.1: pendente. As três tentativas de 07/12/2026 falharam com erro 503 do serviço do Gemini ("high demand"), sem resposta e sem alterar arquivos. Repetir mais tarde.
