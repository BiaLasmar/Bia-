---
description: Constrói ou recupera um case com número, seguindo o doc 03
---

Constrói a ficha de um case. Cliente ou projeto: `$ARGUMENTS`.

**Regra que governa este comando: case sem número não vira peça de venda.**
Se o número não existe, seu trabalho é recuperá-lo — não contorná-lo.

## 1. Descubra o que já existe

Procure em `dados/cases/`, `base/02-icp.md` (tabela dos 15 clientes) e qualquer
relatório do projeto que o usuário tenha.

## 2. Aplique o método de recuperação na ordem do doc 03

| Opção | Quando | O que fazer |
|---|---|---|
| **A** | O relatório final tem baseline | Extraia antes/depois direto de lá |
| **B** | ← tente sempre primeiro | Escreva a mensagem para o ex-cliente pedindo o número |
| **C** | Impacto financeiro não rastreável | Meça processo: dias de fechamento, relatórios eliminados, % de retrabalho, tempo de resposta a orçamento |
| **D** | Último recurso | Case qualitativo, **só** com citação literal autorizada |

Na Opção B, gere a mensagem pronta a partir do modelo do doc 03 — preenchida com
nome, projeto e métrica reais, nunca com placeholders genéricos. E lembre ao
usuário: essa mensagem **também** é o contato de reativação do doc 04. Um
disparo, dois resultados.

## 3. Preencha a ficha

Salve em `dados/cases/case-NN.md` com todos os campos do doc 03. Campo sem
resposta fica `[ ]` — nunca preenchido por dedução.

O campo mais esquecido e mais útil: **"objeção de venda que derruba"**. Um case
serve para matar uma objeção específica. Se você não sabe qual, o case não vai
ser usado por ninguém.

## 4. Gere as três versões

Só depois da ficha completa e com número de origem declarada:

**Uma linha** (para e-mail frio e assinatura)
> [Indústria de X] cortou [métrica] de [antes] para [depois] em [prazo].

**Um parágrafo** (para one-pager e LinkedIn)
> Dor na fala do cliente → o que a EJ fez (3 bullets sem jargão) → número →
> depoimento literal.

**Uma página** (para proposta)
> Contexto · Diagnóstico · O que foi feito · Resultado com origem do número ·
> Depoimento · O que faríamos diferente hoje.

A última seção da versão de uma página — "o que faríamos diferente hoje" — é o
que separa uma EJ de um folder. Sócio de PME confia em quem admite limite.

## 5. Feche

Se o case ficou sem número, diga com todas as letras:

> Este case **não pode** ser usado em peça de venda ainda. Falta: [o quê].
> Próximo passo: [Opção B — ligar para [nome]] · Responsável: [ ] · Até: [ ]

E registre o status em `base/03-banco-de-cases.md`.
