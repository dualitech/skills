# Lente de especificação

Perguntas para transformar uma ideia de sistema em decisões. Use as que mudam o desenho; não é um formulário.

## Atores e fluxos

- Quem usa o sistema (pessoas, outros sistemas, rotinas agendadas)?
- Qual é o fluxo principal, passo a passo? E os dois fluxos alternativos mais comuns?
- O que é síncrono (o usuário espera) e o que pode ser assíncrono?

## Dados

- Quais são as entidades principais e como se relacionam?
- Quem é a fonte da verdade de cada dado?
- Quanto dado entra por dia, e por quanto tempo precisa ser guardado?
- Há dado pessoal ou sensível? Que regras se aplicam (LGPD, retenção, exclusão)?

## Integrações

- Com quais sistemas externos ele conversa? Em que formato e com que garantia?
- O que acontece quando cada integração está lenta ou fora do ar?
- Quem controla o contrato de cada integração?

## Requisitos não funcionais

- Disponibilidade esperada? Quanto tempo fora do ar é aceitável por mês?
- Latência aceitável nas operações principais (p95)?
- Carga típica e de pico? Cresce como?
- Limite de custo mensal?

## Falhas e consistência

- O que não pode ser perdido nem duplicado (pagamento, pedido, mensagem)?
- Como as operações se comportam se repetidas (idempotência)?
- Como o sistema se recupera de uma falha no meio de uma operação?

## Segurança

- Como os usuários e os sistemas se autenticam? Quem pode fazer o quê?
- Onde ficam os segredos?
- Qual é a superfície exposta à internet?

## Operação

- Como se publica uma versão nova sem parar o sistema?
- Que métricas e alertas dizem que ele está saudável?
- Quem é chamado quando falha, e com qual informação?

## Evolução

- O que provavelmente vai mudar no primeiro ano?
- Qual decisão de hoje seria a mais cara de desfazer?
- Qual é a menor versão que já pode ir para produção?
