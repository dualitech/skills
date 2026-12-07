# Modelo de ADR (`docs/adrs/NNN-titulo.md`)

Numeração com três dígitos, sequencial, sem reaproveitar números. Título curto, em minúsculas e com hífens no nome do arquivo.

```markdown
# NNN. <Título da decisão>

- **Situação:** Proposto | Aceito | Substituído por NNN | Descontinuado
- **Data:** AAAA-MM-DD

## Contexto

O problema, as forças em jogo (requisitos, restrições, prazos) e por que é preciso decidir agora.

## Alternativas consideradas

1. **<Alternativa A>:** como seria; prós; contras.
2. **<Alternativa B>:** como seria; prós; contras.

## Decisão

O que foi escolhido, em uma ou duas frases afirmativas.

## Consequências

- **Positivas:** o que melhora.
- **Negativas:** o que piora ou fica mais difícil, e como será tratado.
- **Para revisitar se:** o sinal que faria reabrir a decisão.
```

## Quando vale um ADR

- Havia pelo menos duas alternativas reais.
- A decisão é cara de desfazer (formato de dados, fornecedor, contrato de API, linguagem, topologia).
- Alguém no futuro vai perguntar "por que foi feito assim?".

Escolhas pequenas e reversíveis não precisam de ADR.
