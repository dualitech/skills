# Service, Ingress e tráfego

## Service

- O `selector` do Service precisa casar com os labels do template do Pod. É a causa mais comum de "Service sem endpoints".
- Use **portas nomeadas** no container (`name: http`) e `targetPort: http` no Service: trocar a porta da aplicação não quebra o Service.
- Tipo `ClusterIP` por padrão. `NodePort` e `LoadBalancer` só quando houver motivo; para HTTP, prefira Ingress.

```sh
kubectl get endpointslices -l kubernetes.io/service-name=<service>   # o Service encontrou Pods?
```

## Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
spec:
  ingressClassName: nginx
  tls:
    - hosts: [api.exemplo.com]
      secretName: api-tls
  rules:
    - host: api.exemplo.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: api, port: { name: http } }
```

- `ingressClassName` explícito: sem ele, o comportamento depende do padrão do cluster.
- `pathType` sempre declarado (`Prefix` ou `Exact`).
- Anotações são específicas do controlador (NGINX, Traefik): diga qual está sendo usado.
- Para domínio local sem custo, `sslip.io` ou `/etc/hosts` resolvem o host para o cluster.

## Rollout sem queda

1. `readinessProbe` correta: o Pod novo só recebe tráfego quando está pronto.
2. `maxUnavailable: 0` e `maxSurge: 1` na estratégia `RollingUpdate`.
3. Encerramento gracioso: a aplicação para de aceitar conexões no `SIGTERM` e termina as em andamento dentro do `terminationGracePeriodSeconds`.
4. Acompanhe com `kubectl rollout status deployment/<nome>` e volte com `kubectl rollout undo` se os erros 5xx subirem.

## Depuração de rede

```sh
kubectl describe ingress <nome>
kubectl get endpointslices -l kubernetes.io/service-name=<service>
kubectl run tmp --rm -it --image=curlimages/curl --restart=Never -- curl -sv http://<service>.<namespace>:<porta>/healthz
```

O último comando cria um Pod temporário: use só com o pedido do usuário.
