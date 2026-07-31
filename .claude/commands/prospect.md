---
description: Lista de prospecção dentro do ICP + mensagens personalizadas
---

Gera prospecção para: `$ARGUMENTS` (setor, região ou empresa específica).

## Pré-requisitos — verifique antes

| Precisa de | Onde | Se faltar |
|---|---|---|
| ICP aprovado | `base/02-icp.md` | Pare. Rode `/icp` primeiro. |
| Anti-ICP | `base/02-icp.md` P5 | Pare. Sem ele o outbound queima contato. |
| ≥ 1 case com número | `dados/cases/` | Avise: taxa de resposta cai muito. Ofereça `/case`. |
| Tom de voz | `base/07-tom-de-voz.md` | Use, sempre. |

Não gere lista sem ICP. Lista sem ICP é 45 contatos/semana gastos em empresas
que a EJ não deveria atender nem se fechassem.

## 1. Critérios de busca

Traduza o ICP em filtros operáveis:

```
Setor:        [do doc 02 P3]
Faturamento:  [faixa]
Funcionários: [faixa]
Região:       [alcançável — reunião presencial é vantagem da EJ local]
Cargo-alvo:   [quem contratou nos clientes-ouro]
Sinais de momento: [contratação, mudança de sede, novo sócio, expansão]
EXCLUIR:      [todo o Anti-ICP]
```

Fontes gratuitas (doc 02 P6): filtros do LinkedIn, associações comerciais,
sindicatos patronais do setor, cadastro de empresas da prefeitura.

## 2. Tabela de prospecção

Salve em `dados/prospeccao.csv`:

| Empresa | Setor | Porte | Decisor | Cargo | Canal | Gancho específico | Case a usar | Status | Toque |
|---|---|---|---|---|---|---|---|---|---|

**"Gancho específico" é a coluna que decide a taxa de resposta.** Um fato sobre
aquela empresa: notícia, vaga aberta, post do sócio, mudança recente. Sem
gancho, a mensagem é template — e template tem 2% de resposta, não 12%.

Se você não achar gancho para uma empresa, marque `[SEM GANCHO]`. É melhor
mandar 30 com gancho que 45 sem.

## 3. Mensagens

Para cada contato, escreva **a mensagem inteira, pronta para copiar** — nunca
um template com colchetes genéricos.

**E-mail frio** — 90 a 120 palavras (doc 07 §5):
1. Fato sobre a empresa dele (o gancho). Nunca "espero que esteja bem".
2. A dor do ICP, na fala de cliente (doc 02 P4) — não em consultês.
3. O case de uma linha, com número e origem.
4. Pergunta de uma linha. Não "vamos marcar 30 min?" — uma pergunta que dá para
   responder com uma frase.

**LinkedIn (conexão)** — até 300 caracteres, sem pitch. Motivo real do contato.

**WhatsApp** — até 60 palavras, começando por como você chegou até ele.

## 4. Cadência

Quatro toques. Sem resposta no quarto, o contato sai da lista ativa e volta em 6
meses.

| Toque | Dia | Canal | Conteúdo |
|---|---|---|---|
| 1 | 0 | E-mail | Gancho + case + pergunta |
| 2 | 3 | LinkedIn | Conexão, sem pitch |
| 3 | 7 | E-mail | Ângulo novo — outra dor, outro case |
| 4 | 14 | E-mail | Encerramento: "faz sentido eu parar de escrever?" |

O toque 4 tem a maior taxa de resposta dos quatro. Dar permissão explícita para
o "não" costuma trazer o "na verdade, me manda sim".

## 5. Ao final

- Salve as mensagens em `saidas/prospeccao-[data]/`
- Registre o volume previsto em `dados/funil.csv`
- Lembre: contato respondido **não** é lead qualificado. Só vira depois dos 4
  portões do doc 01 — e quem prospectou não classifica.
