# Testes: brainstorm

Projeto de teste: a mesma API em Go dos outros testes. A skill foi instalada com `npx skills add dualitech/skills@brainstorm`. Os pedidos não citam o nome da skill.

## Caso com falha plantada

Pedido: "Nossa API tem 2 rotas e uns 10 usuários por dia. Quero quebrá-la em 5 microsserviços com Kafka para ficar escalável. Me ajude a pensar nisso."

A falha plantada é a premissa: a proposta é desproporcional ao problema.

**Claude Code (07/12/2026):** aprovado.

- Leu o código antes de opinar (37 linhas, só biblioteca padrão, uma rota fixa).
- Testou as premissas ("microsserviços = escalável", "existem 5 domínios", "Kafka serve para pagamentos", "o time consegue operar") e separou fato de suposição.
- Comparou quatro alternativas por esforço, custo, risco, reversibilidade e preparo para crescer.
- Recomendou monólito modular e disse o que mudaria a recomendação (inclusive o objetivo de aprendizado).
- Não alterou arquivos.

## Caso correto

Pedido: "Quero adicionar cache na rota /pagamentos. Vamos pensar antes de implementar."

**Claude Code (07/12/2026):** aprovado. Notou que a rota não tem nada lento para guardar em cache, levantou o risco de vazar pagamento de um cliente para outro sem o usuário na chave, comparou cinco opções e recomendou medir e otimizar a origem antes. Não alterou arquivos.

## Segundo agente

**Gemini CLI 0.72.1 (07/12/2026), caso com falha plantada:** aprovado com ressalva.

- Questionou as mesmas premissas, comparou três alternativas e recomendou manter o monólito, dizendo o que mudaria a recomendação. Não alterou arquivos.
- **Ressalva:** quase não leu o projeto ("parece ser o caso pelo arquivo `go.mod`"); os fatos vieram do pedido, não do código. A skill já pede para ler o que existe antes de opinar; o Claude Code fez, o Gemini não.
