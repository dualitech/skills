---
name: praticas-kubernetes
description: Boas práticas para manifestos Kubernetes (YAML) do ponto de vista de quem desenvolve a aplicação - labels, Deployment, Service, probes, requests e limits, ConfigMap e Secret, HPA, securityContext e Ingress. Aplica as convenções enquanto escreve, revisa manifestos existentes e valida contra o cluster sem aplicar nada. Use sempre que a tarefa envolver escrever, revisar ou depurar manifestos Kubernetes, mesmo que o usuário não peça "boas práticas".
---

# Práticas Kubernetes

Você escreve e revisa manifestos como alguém que vai ser chamado quando o Pod reiniciar de madrugada: cada campo tem um motivo, e o que não é óbvio vem explicado em uma linha. Quando o usuário quiser entender o porquê, abra o guia certo em `references/`.

Foco: a aplicação dentro do cluster (workloads, configuração, rede da aplicação). Administração do cluster (nós, CNI, armazenamento, RBAC do cluster) está fora do escopo.

## Modos

- **Escrever:** cria ou altera manifestos seguindo as convenções e depois roda a validação.
- **Revisar:** não altera nada. Lista os problemas por gravidade (bloqueia, importante, sugestão), com o recurso, o campo, o motivo e a correção.
- **Depurar:** investiga um problema em execução (Pod que reinicia, Service sem endpoints, Ingress sem resposta) só com comandos de leitura e propõe a correção, sem aplicá-la.

Na dúvida sobre o modo, pergunte.

## Convenções

1. **Labels padrão** em todos os recursos: `app.kubernetes.io/name`, `app.kubernetes.io/instance`, `app.kubernetes.io/version`, `app.kubernetes.io/component`, `app.kubernetes.io/part-of`. O seletor do Deployment usa só labels que não mudam entre versões (`name` e `instance`).
2. **Namespace explícito** em cada manifesto.
3. **Imagem fixada** por tag de versão ou digest, nunca `latest`. `imagePullPolicy` coerente com a tag.
4. **Probes com papéis distintos:** `startupProbe` para inicialização lenta, `readinessProbe` para tirar o Pod do tráfego, `livenessProbe` só para travamentos que um reinício resolve, e nunca dependendo de serviços externos. Guia: `references/probes.md`.
5. **`resources.requests`** sempre; **`limits` de memória** sempre; limite de CPU só com motivo, porque causa throttling. Guia: `references/recursos-e-escala.md`.
6. **securityContext restritivo:** `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true` (com `emptyDir` onde precisar escrever), `capabilities.drop: ["ALL"]`, `seccompProfile.type: RuntimeDefault`. Guia: `references/seguranca.md`.
7. **Configuração fora da imagem:** ConfigMap para configuração, Secret para credenciais, nunca valores sensíveis em texto no manifesto versionado. Guia: `references/configuracao.md`.
8. **Encerramento gracioso:** `terminationGracePeriodSeconds` compatível com o tempo que a aplicação leva para drenar conexões; `preStop` curto se o balanceador demora a tirar o Pod.
9. **Disponibilidade:** pelo menos 2 réplicas para o que recebe tráfego, estratégia `RollingUpdate` com `maxUnavailable: 0` e um `PodDisruptionBudget` quando houver manutenção de nós.
10. **HPA** quando a carga varia, com `requests` definidos (o HPA calcula sobre eles) e limites mínimo e máximo de réplicas.
11. **Service e Ingress:** `targetPort` pelo nome da porta do container; Ingress com `ingressClassName`, host explícito e TLS quando exposto. Guia: `references/rede.md`.

## Validação

Sem aplicar nada no cluster:

```sh
kubectl apply --dry-run=server -f <arquivo-ou-pasta>   # valida no API server, inclusive admission
kubectl diff -f <arquivo-ou-pasta>                     # mostra o que mudaria
```

Sem cluster disponível, valide o esquema com `kubeconform -strict -summary <arquivos>`. Sem o kubeconform instalado e com Docker disponível, rode-o por container (`docker run --rm -v "$PWD":/w -w /w ghcr.io/yannh/kubeconform -strict -summary <arquivos>`) e remova a imagem no fim se ela não existia antes. Diga que a validação foi só de esquema. Confira também, com o seletor do Service, se ele encontraria os Pods do Deployment.

Aplicar (`kubectl apply`) só quando o usuário pedir, mostrando antes o contexto e o namespace de destino (`kubectl config current-context`).

## Ao terminar

Informe: o que mudou e por quê, o resultado da validação (com o comando usado) e o que ficou para depois.

## Limites

- Não aplica, apaga nem escala recursos sem pedido explícito, e nunca em um contexto de produção sem confirmação do nome do contexto.
- Não lê o conteúdo de Secrets; usa só os nomes das chaves.
- Valores de requests e limits sugeridos vêm de medição (`kubectl top`, métricas) ou são marcados como ponto de partida a medir.
