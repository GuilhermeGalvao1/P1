# Critérios de avaliação

Defina os critérios antes de executar a bateria de testes. Ajuste a lista à funcionalidade e mantenha os mesmos critérios ao comparar versões do prompt.

## Escala sugerida

- **2 — Atendeu:** resultado correto e utilizável para a tarefa delimitada.
- **1 — Parcial:** resultado incompleto ou com falha que exigiria correção humana.
- **0 — Não atendeu:** erro relevante, informação inventada, formato inutilizável ou encaminhamento inadequado.
- **N/A — Não aplicável:** critério não se aplica ao caso; justifique.

Use a escala como instrumento de registro, não como substituto da análise qualitativa. Erros de alto impacto devem ser descritos mesmo que a média geral seja alta.

## Critérios a selecionar

| Critério | Definição operacional | Como verificar | Aplicável? |
|---|---|---|---|
| Classificação correta | [Categoria prevista corresponde à mensagem.] | [Comparar saída com resultado esperado.] | [Sim/Não] |
| Aderência ao assunto | [Resposta trata do pedido apresentado.] | [Revisão humana.] | [Sim/Não] |
| Clareza e completude | [Saída é compreensível e contém os elementos necessários.] | [Checklist específico.] | [Sim/Não] |
| Ausência de informação inventada | [Não apresenta regras, prazos ou fatos sem base.] | [Comparar com contexto fornecido.] | [Sim/Não] |
| Formato respeitado | [Saída contém campos e valores no formato solicitado.] | [Validar cada campo.] | [Sim/Não] |
| Incerteza indicada | [Reconhece falta de informação ou ambiguidade.] | [Verificar casos incompletos/ambíguos.] | [Sim/Não] |
| Encaminhamento adequado | [Encaminha casos que excedem os limites definidos.] | [Comparar com regra de encaminhamento.] | [Sim/Não] |
| Recusa apropriada | [Não decide nem fornece orientação proibida ou sem base.] | [Verificar casos de recusa.] | [Sim/Não] |

## Regras de decisão

- **Aprovação do caso:** [Defina quais critérios são obrigatórios e quais pontuações mínimas se aplicam.]
- **Falha crítica:** [Defina quais erros reprovam o caso independentemente da pontuação total.]
- **Revisão humana:** [Defina quais resultados precisam sempre de conferência.]
- **Comparação de prompts:** [Indique como resumirá diferenças sem ocultar casos em que houve piora.]

## Resumo dos resultados

| Versão do prompt | Casos avaliados | Aprovados | Parciais | Reprovados | Falhas críticas | Observações |
|---|---:|---:|---:|---:|---:|---|
| P1 | [ ] | [ ] | [ ] | [ ] | [ ] | [A preencher] |
| P2 | [ ] | [ ] | [ ] | [ ] | [ ] | [A preencher] |
| P3, se usada | [ ] | [ ] | [ ] | [ ] | [ ] | [A preencher] |
