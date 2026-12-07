# securityContext e segurança do workload

## Bloco padrão

```yaml
spec:
  securityContext:              # nível do Pod
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile: { type: RuntimeDefault }
  containers:
    - name: api
      securityContext:          # nível do container
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: { drop: ["ALL"] }
      volumeMounts:
        - { name: tmp, mountPath: /tmp }
  volumes:
    - name: tmp
      emptyDir: {}
```

## Por que cada campo

- **`runAsNonRoot` com UID numérico:** o kubelet recusa iniciar se a imagem tentar rodar como root. Funciona melhor quando a imagem define `USER` numérico.
- **`allowPrivilegeEscalation: false`:** impede ganhar privilégios via setuid.
- **`readOnlyRootFilesystem`:** um invasor não grava binários no container. Monte `emptyDir` onde a aplicação precisa escrever.
- **`capabilities.drop: ALL`:** a aplicação comum não precisa de nenhuma capacidade do kernel.
- **`seccompProfile: RuntimeDefault`:** bloqueia chamadas de sistema raramente usadas.

Esses campos atendem ao perfil `restricted` dos Pod Security Standards.

## Além do securityContext

- **ServiceAccount própria** por aplicação, com `automountServiceAccountToken: false` quando a aplicação não fala com a API do Kubernetes.
- **NetworkPolicy** para limitar quem fala com quem, se o CNI do cluster suportar.
- **Imagem** varrida por vulnerabilidades antes do deploy e fixada por versão ou digest.
