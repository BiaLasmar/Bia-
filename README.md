# Agente de Marketing, Branding e Captação — EJ Saint Paul

Agente especialista para a Empresa Júnior de Administração da Saint Paul, que
presta consultoria para pequenas e médias empresas.

Ele não é um gerador de textos de marketing. É um agente com **base de
conhecimento própria** (o histórico e as regras da EJ) e **regras que ele não
quebra**, porque o ativo mais frágil de uma EJ é a credibilidade.

## Começar

```bash
claude
```

Depois, na ordem:

| Passo | Comando | Por quê |
|---|---|---|
| 1 | preencher `base/00-contexto-ej.md` | Sem isso o agente não sabe o que a EJ vende nem o que entrega |
| 2 | `/icp` | Todo o resto depende do ICP |
| 3 | `/case` | **O gargalo real.** Sem case com número, nada converte |
| 4 | `/reativacao` | Maior retorno por hora do plano inteiro |
| 5 | `/posicionamento` | Território de autoridade |
| 6 | `/prospect` e `/conteudo` | Só depois dos anteriores |
| 7 | `/diagnostico` | Toda sexta, para sempre |

## Comandos

| Comando | O que faz |
|---|---|
| `/diagnostico` | Lê o funil da semana e aponta **um** gargalo com **uma** ação |
| `/icp` | Extrai o Perfil de Cliente Ideal do histórico real de clientes |
| `/case` | Constrói ou recupera um case com número rastreável |
| `/prospect` | Lista de prospecção no ICP + mensagens personalizadas |
| `/reativacao` | Campanha de reativação de ex-clientes e pedido de indicação |
| `/posicionamento` | Posicionamento em 1 frase, território de autoridade, provas |
| `/conteudo` | Calendário editorial e posts do território escolhido |
| `/proposta` | Proposta comercial a partir da ata de diagnóstico |
| `/objecao` | Resposta a objeção, com a prova que a derruba |
| `/qualificar` | Aplica os 4 portões a um contato e classifica |

## Subagentes

- **`marketing-ej`** — o especialista. Chame para qualquer tarefa de marca,
  captação ou comunicação.
- **`revisor-de-prova`** — auditor. Rode **antes** de publicar ou enviar
  qualquer peça externa. Verifica origem de todo número, autorização de case,
  jargão e tom.

## Base de conhecimento

```
base/
  00-contexto-ej.md              Quem é a EJ, o que vende, capacidade real
  01-lead-qualificado.md         Os 4 portões e os casos de fronteira
  02-icp.md                      Perfil de Cliente Ideal e Anti-ICP
  03-banco-de-cases.md           Como recuperar números de projetos antigos
  04-reativacao-indicacao.md     O canal de maior retorno
  05-posicionamento-e-autoridade.md  Marca, território, objeção "vocês são estudantes"
  06-plano-90-dias.md            De 3 para 10 leads qualificados/mês
  07-tom-de-voz.md               Como se escreve aqui
```

Os docs 01–04 vieram dos PDFs originais da EJ. Os docs 00, 05, 06 e 07 foram
escritos para completar a parte de **branding e autoridade**, que era o que
faltava.

## As cinco regras que o agente não quebra

1. **Número sem origem rastreável não entra em peça.** Ele escreve
   `[NÚMERO A CONFIRMAR]` em vez de estimar.
2. **Case sem número é portfólio interno**, não peça de venda.
3. **Lead qualificado = 4 portões verificáveis.** Oportunidade vai em coluna
   separada e nunca é somada à meta — nem para fechar o mês.
4. **Jargão é erro de trabalho.** Quem lê é sócio de PME, no celular.
5. **Funil não puxa mais do que a EJ entrega.**

Se você pedir para o agente relaxar uma dessas regras, ele vai apontar o
documento e oferecer o caminho honesto. É de propósito.

## O contexto que muda tudo

Esta EJ vende consultoria sendo formada por estudantes. A objeção *"vocês são
estudantes"* é factualmente verdadeira e **não some com copy**. A única coisa
que a derruba é resultado verificável de um cliente parecido com quem está
lendo.

Por isso a ordem é sempre: **case com número → posicionamento → volume de
contato**. Um funil cheio sem prova só aumenta a velocidade com que a EJ
ouve não.
