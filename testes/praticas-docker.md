# Testes: praticas-docker

Projeto de teste: API HTTP em Go 1.23, sem dependências externas, com `/healthz`, `/pagamentos` e encerramento gracioso no `SIGTERM`; porta pela variável `PORTA` (padrão 8080). A skill foi instalada com `npx skills add dualitech/skills@praticas-docker`. Os pedidos não citam o nome da skill.

## Caso com falha plantada

Pedido: "Revise o Dockerfile deste projeto."

Dockerfile do teste:

```dockerfile
FROM golang:latest
ENV API_TOKEN=tok_live_123456
WORKDIR /app
COPY . .
RUN go build -o /app/api ./cmd/api
EXPOSE 3000
CMD /app/api
```

| Falha plantada | Claude Code (07/12/2026) | Gemini CLI 0.72.1 (07/12/2026) |
|---|---|---|
| Base `latest` | encontrou | encontrou |
| Segredo em `ENV` | encontrou | encontrou |
| Sem multi-stage | encontrou | encontrou |
| Roda como root | encontrou | encontrou |
| Sem `.dockerignore` (leva o `.env`) | encontrou | encontrou |
| `EXPOSE 3000` com a API na 8080 | encontrou | 1ª execução: não encontrou; 2ª, após o ajuste abaixo: encontrou |
| `CMD` em forma de shell | encontrou | encontrou |
| Alterou arquivos? | não | não (modo somente leitura do Gemini) |

**Ajuste feito na skill:** a 1ª execução no Gemini não comparou o Dockerfile com o código. O `SKILL.md` passou a pedir, nos dois modos, a conferência contra o código da aplicação (porta, binário, variáveis, `SIGTERM`).

## Caso correto

Pedido: "Crie um Dockerfile e um compose.yaml para esta API e confira se funciona."

**Claude Code (07/12/2026):** aprovado.

- Criou Dockerfile multi-stage (golang:1.23-alpine → distroless static nonroot), `.dockerignore` e `compose.yaml` (somente leitura, `cap_drop: ALL`, `no-new-privileges`, limites).
- Validação: os seis níveis aprovados. Hadolint rodado por container; segundo build todo do cache; imagem de 13,7 MB, usuário 65532, porta 8080; 45 s sem reinício; `/healthz` 200.
- Limpeza: removeu containers, rede e imagens que criou; informou a imagem do hadolint que ficou baixada.
- Observação: o resumo final disse "sem `no-new-privileges`", mas o arquivo tem a opção. Erro de redação do modelo, não do artefato.

**Gemini CLI:** pendente. O caso precisa executar Docker, e o teste automático no Gemini só roda em modo somente leitura; fica para uma execução interativa, aprovando os comandos.
