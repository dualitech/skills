# Modelo do TRD (`docs/trd.md`)

Use as seções que se aplicam ao projeto e remova as vazias. Marque como `A confirmar` o que ainda não tem fonte.

```markdown
# TRD — <nome do projeto>

Documento técnico global: o que é verdade hoje sobre a stack, a arquitetura e as decisões do projeto.
Última revisão: AAAA-MM-DD.

## 1. Visão geral

O que o sistema faz, para quem, em 3 a 5 frases. Limites: o que o sistema não faz.

## 2. Stack

| Camada | Tecnologia | Versão | Fonte |
|---|---|---|---|
| Linguagem | | | `go.mod` |
| Framework | | | |
| Banco de dados | | | |
| Infraestrutura | | | |
| CI/CD | | | |
| Observabilidade | | | |

## 3. Arquitetura

Componentes principais e como se comunicam. Um diagrama simples (Mermaid ou texto) quando ajudar.
Fluxo principal de uma requisição, do cliente ao dado.

## 4. Requisitos não funcionais

| Requisito | Meta | Como é medido | Fonte |
|---|---|---|---|
| Disponibilidade | | | A confirmar |
| Latência (p95) | | | |
| Volume | | | |
| Segurança | | | |
| Custo | | | |

## 5. Dependências externas

| Serviço | Para quê | Limites e custo | O que acontece se cair |
|---|---|---|---|

## 6. Padrões

Convenções que todo código segue: estrutura de pastas, nomes, tratamento de erros, logs, testes, versionamento, branches e revisão.

## 7. Ambientes

Quais existem (local, teste, produção), como se publica em cada um e onde ficam as configurações e os segredos (sem valores).

## 8. Decisões globais

| ADR | Decisão | Situação |
|---|---|---|
| [001](adrs/001-exemplo.md) | | Aceito |

## 9. Pontos a confirmar

Lista dos itens marcados como `A confirmar`, com quem pode responder.

## Histórico

| Data | Mudança |
|---|---|
```
