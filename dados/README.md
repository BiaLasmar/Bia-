# dados/

Planilhas vivas. O agente lê daqui e escreve aqui.

| Arquivo | O que é | Quem preenche | Quando |
|---|---|---|---|
| `funil.csv` | Números da semana. **Qualificados e oportunidades em colunas separadas** | Classificador designado | Toda sexta, antes do `/diagnostico` |
| `clientes-historico.csv` | Últimos 15 clientes, base do ICP | Diretoria de projetos | Semana 1, uma vez |
| `ex-clientes.csv` | Lista de reativação, todos os ex-clientes | Comercial | Semana 1, depois status contínuo |
| `objecoes.csv` | Toda objeção recebida | Quem atendeu | A cada reunião |
| `prospeccao.csv` | Gerado pelo `/prospect` | Agente | A cada ciclo |
| `cases/` | Fichas de case, uma por arquivo | Responsável do case | Semana 1 a 4 |

## A coluna que decide tudo

`horas_reais` em `clientes-historico.csv`. É a que ninguém preenche e a que
separa cliente bom de prejuízo com aparência de sucesso. Se não houver registro,
estime com quem tocou o projeto — estimativa grosseira vale mais que campo vazio.

## A regra que não se quebra

Nunca preencha um número que você não consegue rastrear. Campo vazio é
informação; campo inventado é dano.
