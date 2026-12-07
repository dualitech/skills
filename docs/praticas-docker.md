---
nome: praticas-docker
categoria: devops
resumo: Escreve e revisa Dockerfile, imagens e Docker Compose com boas práticas, e confere o resultado com uma validação em seis níveis que não altera os arquivos do projeto.
relacionadas: [praticas-kubernetes, pipeline-github-actions]
---

## Quando usar

Sempre que você for criar, revisar, otimizar ou depurar um Dockerfile, uma imagem ou um `compose.yaml`. A skill entra mesmo sem você pedir "boas práticas".

## Como funciona

Tem dois modos:

- **Escrever:** aplica as convenções direto no código e explica cada escolha em uma linha. Entre elas: multi-stage, base fixada por versão, ordem das camadas para aproveitar o cache, usuário sem privilégio, `.dockerignore`, segredos fora das camadas, healthcheck e redes separadas no Compose.
- **Revisar:** não altera nada. Lista os problemas por gravidade, com a linha, o motivo e a correção proposta.

Depois de escrever, a skill roda a **validação em seis níveis**:

1. **Lint** com hadolint.
2. **Build**, conferindo se o cache funciona.
3. **Inspeção da imagem:** usuário, tamanho, camadas e porta.
4. **Subida no Compose**, com um nome de projeto próprio.
5. **Estabilidade:** sem reinícios nem erros recorrentes no log.
6. **Resposta HTTP** do endpoint de saúde.

A validação não altera nenhum arquivo do projeto e remove ao final o que ela mesma criou. Se uma ferramenta faltar, o nível aparece como pulado, nunca como aprovado.

## Estrutura

```
praticas-docker/
├── SKILL.md                       # modos, convenções, regras da validação e limites
└── references/
    ├── validacao.md               # os seis níveis, com comandos e critérios de aprovação
    ├── camadas-e-cache.md         # por que a ordem importa e como o multi-stage funciona
    ├── imagem-base.md             # scratch, distroless, alpine, slim: quando usar cada uma
    ├── seguranca.md               # usuário, segredos, varredura e execução segura
    └── compose.md                 # redes, healthcheck, volumes, variáveis e perfis
```

O agente só lê os guias de `references/` quando você pergunta o porquê ou quando o caso exige.

## Pré-requisitos

- Docker com o plugin Compose.
- Opcionais: hadolint (lint) e Trivy (varredura de vulnerabilidades). Sem eles, os níveis correspondentes são pulados e informados.

## Exemplos de uso

- "Crie um Dockerfile para esta API em Go."
- "Revise o meu Dockerfile e o compose.yaml."
- "Por que a minha imagem tem 900 MB?"
- "Valide se o compose sobe e a API responde."

## Limitações

- Não publica imagens em registros nem mexe em recursos de nuvem.
- A validação HTTP precisa de um endpoint de saúde. Sem ele, a skill usa um teste equivalente e diz qual foi.
- Escrita no formato aberto de skills (`SKILL.md`), usado pelo Claude Code e por outros agentes. Os resultados variam conforme o modelo.
