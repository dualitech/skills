# Requests, limits e HPA

## Requests e limits

- **`requests`** é o que o scheduler reserva para o Pod. Sem requests, o Pod pode ser colocado num nó sem espaço e o HPA não consegue calcular uso percentual.
- **`limits.memory`** é o teto. Passou dele, o container é morto (`OOMKilled`). Defina sempre.
- **`limits.cpu`** limita por throttling: a aplicação fica lenta em vez de morrer. Em muitas aplicações, é melhor não definir e deixar só o request; defina quando precisar isolar vizinhos ruidosos.

## Como chegar nos números

1. Comece com um ponto de partida declarado como provisório (por exemplo, 100m de CPU e 128Mi de memória para uma API pequena).
2. Rode carga realista e meça: `kubectl top pod`, ou o percentil 95 de uso nas métricas.
3. `requests` perto do uso típico; `limits.memory` com folga sobre o pico observado (por exemplo, 1,5×).
4. Revise depois de mudanças grandes na aplicação.

Para Go, Java e Node, alinhe o runtime ao limite (`GOMEMLIMIT`, `-XX:MaxRAMPercentage`, `--max-old-space-size`), senão o coletor de lixo não sabe do teto.

## Classes de QoS

| Classe | Quando | Efeito |
|---|---|---|
| Guaranteed | requests = limits para CPU e memória | Último a ser despejado sob pressão |
| Burstable | requests menores que limits | Intermediário |
| BestEffort | nada definido | Primeiro a ser despejado |

## HPA

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: api }
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 70 }
```

- Precisa do metrics-server no cluster.
- O percentual é sobre o `request`, não sobre o limite.
- Não defina `replicas` no Deployment gerenciado pelo HPA, ou cada `apply` desfaz a escala.
- `behavior.scaleDown.stabilizationWindowSeconds` evita sobe e desce rápido.
