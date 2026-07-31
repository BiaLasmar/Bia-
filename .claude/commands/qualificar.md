---
description: Aplica os 4 portões do doc 01 a um contato e classifica
---

Contato a classificar: `$ARGUMENTS`.

Leia `base/01-lead-qualificado.md` — a versão em vigor, com as definições que a
diretoria aprovou. Se o doc ainda estiver em rascunho, avise: classificação sem
protocolo aprovado é opinião.

## Os quatro portões

São portões, **não pesos**. Nenhum "3 de 4 está ótimo". Ou passa nos quatro, ou
não é lead qualificado.

| # | Portão | Evidência exigida | Passou? |
|---|---|---|---|
| 1 | Dentro do ICP | Setor + faturamento + região conferidos no doc 02 | |
| 2 | Acesso ao decisor | O contato decide, ou nomeou quem decide | |
| 3 | Dor nas palavras dele | Está **escrito no CRM** o que a pessoa falou | |
| 4 | Reunião de diagnóstico realizada | Data no calendário, com ata | |

Para cada portão, exija a evidência. "Acho que sim" reprova. Se o portão 3 não
tem a frase literal do cliente registrada, ele não passou — e a diferença entre
"eles têm problema de processo" (dedução da EJ) e "eu não sei quanto custa cada
peça que eu produzo" (fala dele) é a diferença entre um lead e um palpite.

## Casos de fronteira

Se o contato cair em um dos casos do doc 01 §2, **use a decisão registrada lá**.
Se a decisão está em branco, não decida sozinho: pare e diga que a diretoria
precisa resolver esse caso antes — e que decidir agora, com a meta na mesa, é
exatamente o que o doc mandou evitar.

## Conflito de interesse

Pergunte quem gerou o lead. **Quem gerou não classifica** (doc 01 §3). Se a
pessoa pedindo a classificação é quem prospectou, aponte isso e nomeie o
classificador designado. Não é acusação — o incentivo é estrutural.

## Saída

```
CONTATO: [empresa] — [nome, cargo]

PORTÃO 1 — ICP .................. [PASSOU / NÃO] · evidência: [ ]
PORTÃO 2 — Decisor .............. [PASSOU / NÃO] · evidência: [ ]
PORTÃO 3 — Dor declarada ........ [PASSOU / NÃO] · evidência: [ ]
PORTÃO 4 — Reunião realizada .... [PASSOU / NÃO] · evidência: [ ]

CLASSIFICAÇÃO: [LEAD QUALIFICADO / OPORTUNIDADE]
Classificador: [ ]  (não pode ser quem gerou)

O QUE FALTA para virar qualificado: [ação concreta]
Responsável: [ ] · Até: [ ]
```

Contato que não passa nos quatro **não some** — vira oportunidade no CRM, em
coluna separada. Duas contagens resolvem a tensão entre honestidade métrica e
não desperdiçar oportunidade.

Ao final, atualize `dados/funil.csv` nas **duas** colunas.
