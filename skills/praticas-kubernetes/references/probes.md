# Probes: startup, readiness e liveness

| Probe | Pergunta | Se falhar |
|---|---|---|
| `startupProbe` | A aplicação terminou de iniciar? | O kubelet espera; depois de `failureThreshold × periodSeconds`, reinicia. Enquanto não passa, as outras probes não rodam |
| `readinessProbe` | Pode receber tráfego agora? | O Pod sai dos endpoints do Service, sem reiniciar |
| `livenessProbe` | Está travado de um jeito que só reiniciar resolve? | O container é reiniciado |

## Regras

- **Readiness pode olhar dependências** essenciais (banco, cache), porque tirar o Pod do tráfego é reversível. Liveness **não**: se o banco cair, reiniciar todos os Pods só piora.
- **Liveness é opcional.** Sem um travamento conhecido que reinício resolve, prefira não ter liveness a ter uma mal calibrada.
- **Startup para inicialização lenta** (JVM, migrações, cache que aquece), em vez de um `initialDelaySeconds` grande na liveness.
- **Endpoints separados:** por exemplo, `/healthz` (o processo responde) e `/readyz` (está pronto para tráfego).
- **Timeouts realistas:** `timeoutSeconds` de 1 s é o padrão e costuma ser curto sob carga.

## Exemplo

```yaml
startupProbe:
  httpGet: { path: /healthz, port: http }
  periodSeconds: 5
  failureThreshold: 24        # até 2 minutos para iniciar
readinessProbe:
  httpGet: { path: /readyz, port: http }
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
livenessProbe:
  httpGet: { path: /healthz, port: http }
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 6         # 1 minuto travado antes de reiniciar
```

## Sintomas e causas comuns

- **`CrashLoopBackOff` logo após o deploy:** liveness começou antes de a aplicação subir. Adicione `startupProbe`.
- **Reinícios em cascata quando o banco oscila:** liveness checando o banco.
- **Pods `Running` mas Service sem endpoints:** readiness falhando. Veja `kubectl describe pod` e os eventos.
