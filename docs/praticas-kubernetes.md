---
nome: praticas-kubernetes
categoria: devops
resumo: Escreve, revisa e depura manifestos Kubernetes do ponto de vista de quem desenvolve a aplicação, e valida contra o cluster sem aplicar nada.
relacionadas: [praticas-docker, pipeline-github-actions]
---

## Quando usar

Sempre que você for escrever, revisar ou depurar manifestos Kubernetes: Deployment, Service, Ingress, ConfigMap, Secret, HPA. A skill entra mesmo sem você pedir "boas práticas".

O foco é a aplicação dentro do cluster. Administração do cluster (nós, rede do cluster, armazenamento) fica de fora.

## Como funciona

Tem três modos:

- **Escrever:** aplica as convenções e explica cada campo que não é óbvio. Entre elas: labels padrão, imagem fixada, probes com papéis distintos, requests e limite de memória, securityContext restritivo, configuração em ConfigMap e Secret, encerramento gracioso, réplicas e HPA, Service e Ingress com portas nomeadas.
- **Revisar:** não altera nada. Lista os problemas por gravidade, com o recurso, o campo, o motivo e a correção.
- **Depurar:** investiga um Pod que reinicia, um Service sem endpoints ou um Ingress sem resposta, só com comandos de leitura, e propõe a correção.

A validação usa `kubectl apply --dry-run=server` e `kubectl diff`, que não alteram o cluster. Sem cluster disponível, usa `kubeconform` e avisa que a validação foi só de esquema. A skill só aplica algo no cluster quando você pede, e mostra antes o contexto e o namespace de destino.

## Estrutura

```
praticas-kubernetes/
├── SKILL.md                        # modos, convenções, validação e limites
└── references/
    ├── probes.md                   # startup, readiness e liveness: papéis, regras e sintomas
    ├── recursos-e-escala.md        # requests, limits, QoS e HPA
    ├── seguranca.md                # securityContext e o porquê de cada campo
    ├── configuracao.md             # ConfigMap, Secret e como entregar ao container
    └── rede.md                     # Service, Ingress, rollout sem queda e depuração de rede
```

## Pré-requisitos

- `kubectl` com acesso a um cluster (k3d, kind, minikube ou gerenciado) para a validação completa.
- Opcional: `kubeconform` para validar sem cluster.

## Exemplos de uso

- "Escreva o Deployment e o Service desta API."
- "Revise os manifestos da pasta k8s/."
- "O Pod está em CrashLoopBackOff. O que pode ser?"
- "Adicione HPA e ajuste os recursos."

## Limitações

- Não aplica, apaga nem escala recursos sem pedido explícito.
- Não lê o valor de Secrets, só o nome das chaves.
- Os valores de requests e limits sugeridos são ponto de partida até serem medidos no seu ambiente.
- Escrita no formato aberto de skills (`SKILL.md`), usado pelo Claude Code e por outros agentes. Os resultados variam conforme o modelo.
