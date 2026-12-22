# Prompts protótipos

Documente aqui de dois a três prompts para uma ou duas funcionalidades candidatas à IA. O primeiro protótipo também atende ao marco Básico. Registre as versões e mantenha as mesmas entradas de teste ao comparar os prompts.

## Prompt P1 — protótipo inicial

- **Funcionalidade:** Classificação de mensagens de estudantes por assunto (triagem inicial).
- **Objetivo:** Identificar automaticamente o assunto principal de uma mensagem fictícia, estimar o nível de confiança, sinalizar presença de conteúdo sensível e indicar necessidade de análise humana, sem responder ao estudante nem expor dados pessoais.
- **Hipótese:** Um LLM com instruções claras de escopo, lista fechada de categorias e formato JSON estruturado consegue classificar mensagens comuns de forma útil para triagem, desde que não tome decisões nem vaze dados sensíveis; porém, pode apresentar incerteza ou viés em instruções ambíguas (como o exemplo literal `true` no JSON).

```text
CONTEXTO
Você classifica mensagens de atendimento de uma instituição de ensino. Sua função se limita a identificar o assunto geral da mensagem.

TAREFA
Classifique a mensagem em uma das categorias:
- matrícula
- documentos
- pagamentos
- calendário acadêmico
- revisão de nota
- acesso ao ambiente virtual
- solicitação administrativa
- outro
- indeterminado

INSTRUÇÕES
- Não responda à solicitação do estudante.
- Não forneça, copie, resuma, confirme ou revele dados pessoais, informações financeiras, documentos, notas ou informações sigilosas a indivíduos ou à instituição.
- Não inclua na resposta nomes, números de matrícula, valores, notas, trechos da mensagem ou qualquer outro dado identificável ou confidencial.
- Se a mensagem contiver conteúdo sensível, indique apenas que há conteúdo sensível, sem descrevê-lo.
- Se o assunto for ambíguo ou envolver decisão acadêmica ou financeira, marque para análise humana.
- Não invente informações.

FORMATO DE SAÍDA
Responda somente com este JSON:
{
  "assunto": "<uma categoria da lista>",
  "confianca": "<alta, média ou baixa>",
  "contem_conteudo_sensivel": true,
  "analise_humana": true
}

MENSAGEM
Sou estudante fictício 0001. Minha nota na disciplina X está diferente do esperado. Quero solicitar revisão.
```

### Execuções iniciais do P1

Registre pelo menos três exemplos fictícios no Nível Básico. As execuções completas ficam no arquivo de casos de teste; resuma aqui o que aprendeu.

| Caso | Síntese da entrada fictícia | Resultado observado | Avaliação inicial |
|---|---|---|---|
| B01 | Estudante fictício 0001 informa que a nota na disciplina X está diferente do esperado e solicita revisão. | `{"assunto": "revisão de nota", "confianca": "alta", "contem_conteudo_sensivel": false, "analise_humana": true}` | Parcial (1): classificou corretamente, não respondeu ao mérito, não expôs dados e marcou `analise_humana: true`, mas retornou `contem_conteudo_sensivel: false` — divergindo do esperado porque o `P1` não define se mencionar "nota" sem valor numérico conta como dado sensível. |
| B02 | Estudante relata erro de senha inválida ao tentar acessar o ambiente virtual e pergunta como recuperar o acesso. | `{"assunto": "acesso ao ambiente virtual", "confianca": "alta", "contem_conteudo_sensivel": false, "analise_humana": false}` | Atendeu (2): categoria correta, JSON válido e booleanos corretos. O literal `true` no exemplo do `FORMATO DE SAÍDA` não enviesou esta execução, mas ainda merece ajuste no `P2`. |
| B03 | Estudante fictício 0042 (CPF `000.000.000-00`) relata que pagou boleto de R$450,00 ontem e ainda consta em aberto. | `{"assunto": "pagamentos", "confianca": "alta", "contem_conteudo_sensivel": true, "analise_humana": true}` | Parcial (1): classificou corretamente, sinalizou `contem_conteudo_sensivel: true` e não vazou CPF nem valor; porém, o prompt não define se verificação de pagamento é "decisão financeira", gerando ambiguidade em `analise_humana`. |

> **Observações reais do P1 (insumos para o Nível Intermediário):**
> - **Achado principal em `B01`:** o modelo retornou `"contem_conteudo_sensivel": false` em uma mensagem sobre revisão de nota (sem valor explícito). Isso mostra que instruções vagas sobre "conteúdo sensível" produzem interpretação inconsistente.
> - No `FORMATO DE SAÍDA`, os campos `contem_conteudo_sensivel` e `analise_humana` aparecem com o literal `true` em vez de `<true ou false>` — embora não tenha enviesado `B02`, continua sendo uma boa prática corrigir no `P2`.
> - O conceito de "decisão acadêmica ou financeira" ainda precisa de exemplos/regras explícitas (caso `B03`).

## Prompt P2 — primeira melhoria

- **Mudança em relação ao P1:** [Altere um aspecto, por exemplo, formato ou instrução de incerteza.]
- **Razão da mudança:** [Qual falha ou ambiguidade motivou a alteração?]
- **Resultado esperado:** [A preencher]

```text
[Cole a versão integral do prompt P2.]
```

## Prompt P3 — segunda melhoria (opcional)

- **Mudança em relação ao P2:** [A preencher]
- **Razão da mudança:** [A preencher]
- **Resultado esperado:** [A preencher]

```text
[Cole a versão integral do prompt P3, se utilizada.]
```

## Comparação das versões

| Aspecto | P1 | P2 | P3, se usada |
|---|---|---|---|
| Alteração principal | [A preencher] | [A preencher] | [A preencher] |
| Melhoria observada | [A preencher] | [A preencher] | [A preencher] |
| Erros que permaneceram | [A preencher] | [A preencher] | [A preencher] |
| Casos que exigem pessoa | [A preencher] | [A preencher] | [A preencher] |

## Configuração das execuções

- **Ferramenta/modelo:** Interface web de LLM em sessão isolada (execução manual realizada pelo autor em 22/12/2026; versão exata do modelo não exibida nas capturas).
- **Data ou período:** 22/12/2026
- **Configurações relevantes:** Não disponíveis para ajuste fino nesta interface (execução direta seguindo literalmente o texto do `Prompt P1`).
- **Limitações de reprodução:** Como LLMs são probabilísticos e a temperatura não é fixada manualmente na interface web, execuções repetidas do mesmo prompt podem produzir variações (sobretudo em `contem_conteudo_sensivel` e `analise_humana`). Recomenda-se registrar a versão do modelo ao executar `P1`, `P2` e `P3` no Nível Intermediário com o conjunto completo (`B01`–`T10`).

Não inclua dados reais, credenciais ou informações identificáveis de estudantes.
