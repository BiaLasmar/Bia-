---
description: Proposta comercial a partir da ata de diagnóstico
---

Monta proposta para: `$ARGUMENTS` (empresa ou ata).

## Antes

Só se escreve proposta depois de reunião de diagnóstico realizada — é o portão 4
do doc 01. Se não houve reunião, **não escreva a proposta**: proponha a reunião.
Proposta sem diagnóstico é orçamento, e orçamento sem dor mapeada compete só por
preço, que é a única disputa que uma EJ não deveria querer vencer.

Leia: a ata da reunião · `base/02-icp.md` (dores) · `dados/cases/` (o case do
segmento dele) · `base/00-contexto-ej.md` (capacidade e ticket) ·
`base/07-tom-de-voz.md`.

## Estrutura — 3 a 5 páginas, não mais

### 1. O que ouvimos
A dor **nas palavras dele**, tiradas da ata. Literal, entre aspas quando possível.

Esta é a página que vende. Sócio de PME lê a primeira página e decide se
continua. Se ele se reconhece ali, o resto é detalhe; se lê consultês genérico,
fecha o PDF.

### 2. O que isso está custando
Traduza a dor em número, **com a conta aberta e as premissas dele**. Se o número
vier de estimativa do cliente na reunião, escreva isso: "pela sua estimativa na
nossa conversa". Nunca apresente estimativa como fato apurado.

### 3. O que vamos fazer
Escopo em bullets, sem jargão. Para cada item: o entregável concreto (o
artefato, não a atividade) e o prazo.

**Diga também o que está fora do escopo.** É o item que mais evita atrito no
meio do projeto e o que mais transmite maturidade.

### 4. Como sabemos que funcionou
A métrica, o baseline de hoje e a meta acordada.

Esta seção é o motivo de a EJ ter cases fracos: ninguém mede o "antes". Ao
fechar o baseline aqui, a proposta de hoje vira o case do ano que vem
automaticamente. Insista nela mesmo que o cliente ache desnecessária.

### 5. Quem faz
Nomes, papéis, **professor orientador**. Autoridade emprestada (doc 05 §4)
aparece aqui, não escondida no rodapé.

### 6. Prova
O case do segmento mais próximo, com número e origem. Um case, não um catálogo.

### 7. Investimento e prazo
Valor, forma de pagamento, cronograma com marcos, data de validade da proposta.

Sobre preço: o preço da EJ é baixo porque a estrutura de custo é outra — não
porque a entrega é menor. Se couber uma linha explicando isso, ela evita a
leitura "barato = ruim" (doc 05 §1).

### 8. Próximo passo
Uma ação, com data. Não "aguardamos retorno".

## Ao final

- Salve em `saidas/propostas/[empresa]-[data].md`
- Rode o subagente `revisor-de-prova` antes de enviar
- Registre no `dados/funil.csv` como proposta enviada
- Agende o follow-up: **3 dias úteis**, e sugira o texto dele junto
