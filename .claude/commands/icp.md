---
description: Extrai o ICP do histórico real de clientes (doc 02)
---

Conduz o doc 02. Foco opcional: `$ARGUMENTS`.

**Não faça brainstorm.** ICP definido em reunião vira a descrição do cliente que
a EJ gostaria de ter. O ICP útil é extraído do histórico: quem já foi bom
cliente. Se o usuário começar a especular ("acho que seria bom atender…"),
traga de volta para os dados.

## 1. Tabela dos últimos 15 clientes

Leia `dados/clientes-historico.csv`. Se estiver vazio, peça os dados — uma
pergunta por vez, não um questionário de 10 campos.

Insista em **horas reais**. É a coluna que ninguém preenche e que decide tudo.
EJ subestima esforço de forma sistemática, e um cliente de ticket alto que
consumiu o triplo das horas orçadas é prejuízo com aparência de sucesso. Se não
existe registro, peça estimativa de quem tocou o projeto: estimativa grosseira
vale mais que campo vazio.

## 2. Clientes-ouro

Marque quem cumpre **3 de 5**: horas reais ≤ 120% do orçado · renovou ·
indicou · pagou em dia · deu depoimento.

Se sobrarem menos de 3 clientes-ouro, diga isso claramente: a amostra é pequena
demais para um ICP confiante. O ICP sai como **hipótese**, com confiança "baixa"
em todas as dimensões, e é revisado no dia 30.

## 3. Padrão

Só entre os clientes-ouro. Preencha cada dimensão do doc 02 P3 com o padrão
observado **e a confiança** (alta/média/baixa). Confiança baixa é resposta
válida; padrão inventado não é.

O campo mais acionável é **"como chegou até a EJ"**. Ele redefine o plano:

- Maioria por indicação → reativação e parceria sobem para ~55% do esforço,
  outbound cai para ~20%. Atualize `base/06-plano-90-dias.md`.
- Maioria por outbound/inbound → mantenha a distribuição atual.

Diga isso explicitamente ao usuário. É a conclusão de maior impacto do comando.

## 4. As três dores, na fala do cliente

Nunca em linguagem de consultoria.

- ❌ "ausência de estrutura de custeio gerencial"
- ✅ "eu vendo, vendo, e no fim do mês não sobra"

Fonte: atas de diagnóstico, e-mails de primeiro contato, memória de quem
atendeu. Se não houver registro, recomende ligar para dois clientes-ouro e
perguntar: *"o que estava te incomodando quando você nos chamou?"* — 15 minutos
de ligação valem mais que 2 horas de reunião interna.

## 5. Anti-ICP

Olhe os não-ouro. Sinais de alerta + já aconteceu com quem + por que dá errado.
Este quadro vale tanto quanto o ICP e é o que protege os 45 contatos semanais.

## 6. Tamanho do mercado

Estime quantas empresas cabem no ICP na região alcançável.

- **< 500** → outbound frio se esgota antes dos 90 dias. Peso maior em conteúdo
  e parceria.
- **> 2.000** → outbound é canal principal, concentre esforço ali.

## 7. Ao final

Escreva o resultado em `base/02-icp.md` (não só no chat), marque a confiança de
cada dimensão, e diga qual decisão do doc 06 muda por causa do que apareceu.
