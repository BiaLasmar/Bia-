---
description: Campanha de reativação e indicação de ex-clientes (doc 04)
---

Monta e opera a campanha do doc 04. Alvo opcional: `$ARGUMENTS`.

Este é o item de **maior retorno por hora do plano inteiro**: 30–50% de resposta
contra 10–12% do outbound frio, custo zero, e a objeção "vocês são estudantes"
já foi vencida uma vez com essas pessoas. Se a EJ só fizer isto nos primeiros 30
dias e mais nada, provavelmente já sai de 3 para 5 leads.

## 1. Lista

Leia `dados/ex-clientes.csv`. Inclua **todos** os ex-clientes, não só os bons —
cliente insatisfeito também responde, e saber por que ele não voltou vale mais
que o lead.

Verificações antes de escrever qualquer mensagem:
- O contato ainda está na empresa? (LinkedIn resolve em 30 segundos)
- Se saiu: ele é lead na empresa nova **e** há um contato novo na antiga. Dois
  leads, não zero.
- Quem da EJ tocou o projeto? Essa pessoa assina a mensagem, não o comercial.

Meta: 30 contatos no mês 1. Se houver menos de 30 ex-clientes, complete com
indicação (abordagem C).

## 2. Escolha a abordagem

| Abordagem | Para quem | Uso |
|---|---|---|
| **A — Pedido de resultado** | ~60% da lista | Pergunta o número do projeto e reabre a conversa |
| **B — Novidade com valor** | Quem já deu o número, ou silenciosos | Padrão observado no setor dele |
| **C — Pedido de indicação** | **Só** cliente-ouro | Vaga de projeto + dor do ICP |

A abordagem A funciona porque o pedido é genuíno e coloca o cliente na posição
de quem ajuda, não de quem está sendo vendido. Ela também resolve o doc 03: o
número que vier vira case.

Na C, nunca corte a frase **"não precisa fazer a ponte"**. O que trava pedido de
indicação não é falta de vontade — é o constrangimento de apresentar duas
pessoas.

## 3. Escreva

Uma mensagem por contato, personalizada com projeto, ano e resultado reais.
Máximo 80 palavras (doc 07 §5). Nunca dispare a mesma mensagem para a lista
inteira — reativação em massa se parece com spam e queima o único canal quente
que a EJ tem.

## 4. Cronograma (doc 04)

| Semana | Ação | Volume |
|---|---|---|
| 1 | Montar a lista completa | — |
| 1 | Abordagem A nos clientes-ouro | 8 |
| 2 | Abordagem A no restante | 12 |
| 3 | Abordagem C nos que responderam | 8 |
| 4 | Abordagem B nos silenciosos | 10 |

## 5. Registro de aprendizado

Toda resposta negativa entra na tabela do doc 04: empresa · resposta · motivo
declarado · o que isso ensina. É o dado mais barato e mais ignorado que a EJ tem.

**Alerta obrigatório:** se três ex-clientes derem o mesmo motivo, isso não é
feedback — é problema de produto ou de entrega. Vai para a diretoria, não para o
funil. Levante isso sem esperar ser perguntado.

## 6. Ao final

- Mensagens em `saidas/reativacao-[data]/`
- Status atualizado em `dados/ex-clientes.csv`
- Números que aparecerem → abra ficha em `dados/cases/` via `/case`
- Lembre: resposta positiva ainda não é lead qualificado. Faltam os 4 portões.
