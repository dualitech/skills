# ConfigMap, Secret e variáveis

## O que vai em cada lugar

| Dado | Onde |
|---|---|
| Configuração não sensível (porta, nível de log, URLs públicas) | ConfigMap |
| Credenciais, tokens, chaves | Secret |
| Valor que muda por ambiente | ConfigMap ou Secret por ambiente (Kustomize overlays, Helm values) |
| Valor fixo da aplicação | Código ou imagem |

## Como entregar ao container

- **Variáveis de ambiente** (`envFrom` ou `env.valueFrom`): simples, mas só são lidas na inicialização. Mudou o ConfigMap, reinicie o Pod.
- **Arquivos montados** (`volumes` com `configMap` ou `secret`): atualizados no Pod depois de um tempo, se a aplicação reler o arquivo. Use para certificados e configurações grandes.

Para forçar um rollout quando a configuração muda, inclua um hash do ConfigMap numa anotação do template do Pod (Kustomize e Helm fazem isso).

## Secrets: cuidados

- O Secret do Kubernetes é só codificado em base64, não criptografado. Não versione Secrets com valores reais.
- Alternativas para versionar com segurança: Sealed Secrets, SOPS, External Secrets Operator com um cofre (AWS Secrets Manager, Vault).
- Ao revisar, use os nomes das chaves; não peça nem exiba os valores.
- Prefira montar como arquivo a expor como variável quando a aplicação pode registrar o ambiente em log por engano.

## Exemplo

```yaml
envFrom:
  - configMapRef: { name: api-config }
env:
  - name: DATABASE_PASSWORD
    valueFrom:
      secretKeyRef: { name: api-db, key: password }
```
