# Modelo do glossário (`docs/glossario.md`)

Um termo por linha, em ordem alfabética. O objetivo é que código, documentos e conversa usem a mesma palavra para a mesma coisa.

```markdown
# Glossário

| Termo | Significado no projeto | Não confundir com | Onde aparece |
|---|---|---|---|
| Transação | Pedido de transferência de valor entre duas contas, do recebimento à liquidação | Transação de banco de dados | `internal/transacao`, ADR 002 |
| Liquidação | Momento em que o valor deixa de poder ser estornado | Aprovação | |
```

## Regras

- Registre o termo quando o significado for combinado na conversa, não antes.
- Se dois nomes designam a mesma coisa, escolha um e liste o outro em "Não confundir com" ou como sinônimo a evitar.
- Termo que mudou de sentido: atualize a linha e cite o ADR que motivou a mudança.
