---
description: Diagnóstico semanal do funil — aponta UM gargalo e UMA ação
---

Ritual de sexta-feira, 45 minutos (doc 06). Argumento opcional: `$ARGUMENTS`
(semana específica, ex: `S7`).

## 1. Leia os dados

- `dados/funil.csv` — contatos, respostas, reuniões, qualificados, oportunidades
- `base/01-lead-qualificado.md` — a definição em vigor
- `base/06-plano-90-dias.md` — em que fase estamos e qual o marco

Se `dados/funil.csv` não tem a semana atual, peça os números antes de continuar.
Não estime a semana faltante.

## 2. Monte o quadro

| Etapa | Semana | Média 4 semanas | Meta da fase | Taxa de conversão |
|---|---|---|---|---|

As duas colunas que importam e que quase sempre são confundidas:
**qualificados** e **oportunidades**. Reporte separadas, sempre. Se alguém
somou as duas, aponte isso como o primeiro item do diagnóstico.

## 3. Ache o gargalo

Percorra o funil de trás para frente e pare no **primeiro** degrau que está fora
da faixa esperada:

| Degrau | Faixa saudável | Se está abaixo, o problema é |
|---|---|---|
| Contatos → respostas | 10–12% frio / 30–50% reativação | Lista errada (ICP) ou mensagem genérica |
| Respostas → reuniões | 40–60% | Falta de prova ou CTA fraco |
| Reuniões → qualificados | 50–70% | Lista errada — está falando com quem não decide |
| Qualificados → propostas | 70%+ | Diagnóstico não virou dor mensurável |
| Propostas → fechamento | 25–40% | Preço, escopo, ou objeção não tratada |

Um gargalo. O de cima. Não liste cinco problemas — a EJ tem 45 min por semana e
troca de gestão todo ano.

## 4. Entregue

```
GARGALO DA SEMANA
[degrau] — [número atual] contra [faixa esperada]

POR QUE
[1 parágrafo, com o dado que sustenta]

A ÚNICA MUDANÇA DA PRÓXIMA SEMANA
[ação concreta] · Responsável: [ ] · Até: [ ]

O QUE NÃO MUDAR
[o que está funcionando e alguém vai querer mexer]
```

**Uma mudança por semana.** Mudar três coisas ao mesmo tempo torna impossível
saber o que funcionou — e o playbook do dia 90 é o entregável de maior valor
deste projeto.

## 5. Alertas automáticos

Levante sem ser perguntado, se acontecer:

- Qualificados subindo e reuniões estáveis → provável inflação de métrica.
  Puxe o doc 01 §2 e verifique quem classificou (§3).
- Três ex-clientes com o mesmo motivo de não-retorno (doc 04) → problema de
  produto ou entrega. Vai para a diretoria, não para o funil.
- Projetos em andamento ≥ capacidade do doc 00 → **pare o funil**, não acelere.
