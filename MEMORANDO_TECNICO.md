# Memorando técnico — P1

**De:** Guilherme Galvão Serra Silva    
**Assunto:** Viabilidade do uso de IA no atendimento a estudantes

> **Status:** Nível Básico e **Nível Intermediário concluídos** (`P1`, `P2` e `P3` iterados, critérios definidos antes da bateria completa e 23 execuções reais registradas entre `B01`–`T10`). O **Nível Avançado** (riscos detalhados, mitigações concretas, recomendação final e decisão sobre piloto) permanece pendente.

## 1. Resumo executivo

Uma instituição de ensino digital recebe milhares de mensagens mensais sobre matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas. Este memorando avalia, no estágio inicial (**Nível Básico**), onde o uso de modelos de linguagem (LLMs) faz sentido, onde soluções convencionais são mais adequadas e onde a decisão deve permanecer estritamente humana.

Na análise preliminar, **classificação de mensagens por assunto** mostrou-se a melhor candidata para experimentação com LLM (desde que sem expor dados pessoais e com encaminhamento humano em casos sensíveis ou ambíguos), **encaminhamento ao setor responsável** pode ser resolvido de forma mais simples e confiável por regras determinísticas (`categoria → setor`), e **apoio a decisões de revisão de nota, benefício financeiro ou medida acadêmica** não deve ser delegado a um LLM pelo alto impacto sobre os direitos dos estudantes.

Os três testes reais do `Prompt P1` (`B01`–`B03`, executados em interface web de LLM isolada) confirmaram acerto na categoria nos 3 casos e ausência de vazamento de dados pessoais, mas já expuseram duas falhas de definição no prompt: em `B01`, o modelo marcou `contem_conteudo_sensivel: false` para um pedido de revisão de nota sem valor numérico; em `B03`, não fica claro no prompt se checagem de boleto pago é "decisão financeira". **Decisão preliminar sobre piloto:** *não recomendar implantação ou piloto amplo neste estágio*; aguardar a bateria completa de testes, iterações `P2`/`P3` e análise de riscos nos níveis Intermediário e Avançado.

### Recomendações preliminares em uma página

| Funcionalidade | Recomendação atual (Nível Básico) | Justificativa principal |
|---|---|---|
| Classificação de mensagens por assunto | Candidata a teste (IA com revisão humana) | Tarefa de interpretação de texto livre; `P1` acertou a categoria em `B01`–`B03`, mas requer refinamento no Intermediário. |
| Encaminhamento ao setor responsável | Usar solução não baseada em IA | Uma vez definida a categoria, o roteamento é uma regra determinística simples (`categoria → setor`). |
| Apoio a decisões (revisão de nota, benefício financeiro, medida acadêmica) | Não implementar com IA / manter decisão humana | Alto impacto acadêmico e financeiro, risco de viés, opacidade e respostas inventadas sem acesso às regras reais. |

**Decisão sobre piloto:** Aguardando conclusão dos níveis Intermediário e Avançado (não recomendado no estágio atual)  
**Condição principal:** Concluir iterações de prompt (`P2`/`P3`), testar casos difíceis (`T04`–`T10`) e definir controles concretos de privacidade e supervisão humana.

## 2. Contexto, objetivo e método

### 2.1 Contexto e fluxo atual

Atualmente, a instituição recebe mensagens em texto livre enviadas por estudantes sobre sete temas principais: matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas. A equipe de atendimento realiza manualmente as etapas de:

1. leitura integral da mensagem;
2. identificação do assunto principal (e eventuais assuntos secundários);
3. encaminhamento da solicitação ao setor responsável;
4. elaboração de resposta inicial, quando aplicável.

Essas mensagens frequentemente contêm **dados pessoais, informações financeiras, notas, documentos e histórico acadêmico**, o que eleva o risco operacional e de conformidade com a LGPD caso sejam enviadas sem tratamento para provedores externos de IA.

### 2.2 Objetivo e limites

O objetivo deste projeto é responder de forma fundamentada à pergunta: **"Esse problema deveria realmente ser resolvido com inteligência artificial?"**, indicando onde um LLM agrega valor, onde alternativas mais simples bastam e onde a automação é inadequada.

**Limites do projeto:**
- Este trabalho é uma análise de viabilidade e experimentação, não o desenvolvimento ou implantação de um sistema completo.
- Não há integração com sistemas acadêmicos, banco de dados, interface final, treinamento/ajuste de modelos, automação real de decisões ou envio automático de mensagens.
- **Todos os exemplos e casos de teste utilizados (`B01`–`B03` e demais casos previstos) são 100% fictícios**, sem dados reais ou identificáveis de estudantes.

### 2.3 Método

No **Nível Básico**, adotou-se a seguinte sequência:
1. mapeamento do fluxo atual e decomposição das 6 atividades propostas pela instituição segundo o tipo de trabalho envolvido;
2. seleção e aprofundamento de 3 funcionalidades representativas (uma candidata a LLM, uma resolvível de forma mais simples e uma decisão de alto impacto);
3. criação e estruturação de um primeiro prompt protótipo (`P1`) para classificação de mensagens por assunto;
4. execução inicial de `P1` em 3 casos fictícios (`B01`–`B03`) e registro transparente dos resultados e fragilidades observadas.

As etapas de critérios formais completos, versões `P2`/`P3`, casos adversariais (`T04`–`T10`) e matriz consolidada de riscos serão executadas nos níveis Intermediário e Avançado.

## 3. Decomposição e análise das funcionalidades

Classificação das seis atividades propostas pela instituição pelo tipo de trabalho predominante (`interpretação de linguagem`, `geração de texto`, `aplicação de regra`, `consulta de informação`, `decisão` ou `combinação`):

| Funcionalidade | Entrada | Resultado esperado | Tipo de tarefa | Adequação de LLM | Erros e impactos possíveis | Alternativa sem IA | Revisão humana | Recomendação inicial |
|---|---|---|---|---|---|---|---|---|
| Classificação por assunto *(aprofundada)* | Mensagem em texto livre do estudante | Categoria padronizada, nível de confiança, alerta de conteúdo sensível e sinalização de análise humana | Interpretação de linguagem | Moderada a alta (em triagem, sem decisão) | Categoria errada gera atraso; vazamento de dado sensível em saída; viés em instruções ambíguas | Formulário com menu de seleção; busca por palavras-chave | Necessária em casos ambíguos, múltiplos assuntos ou sensíveis | Candidata a teste (IA com revisão humana) |
| Identificação da prioridade | Mensagem + assunto + prazo/SLA | Nível de prioridade (baixa, média, alta, urgente) | Combinação (interpretação + aplicação de regra) | Baixa a moderada | Priorizar errado pode atrasar casos urgentes ou inflar fila crítica | Regras fixas por categoria e palavras-chave críticas + prazo | Recomendada para exceções | Avaliar solução híbrida ou por regras |
| Encaminhamento ao setor responsável *(aprofundada)* | Categoria identificada (ou seleção do estudante) | Fila/setor de destino (ex.: Secretaria, Financeiro, Suporte TI) | Aplicação de regra | Baixa (desnecessário) | Roteamento inconsistente, custo/latência desnecessários e falta de determinismo | Tabela de mapeamento fixa (`categoria → setor`) e menu | Apenas para casos classificados como `indeterminado`/`outro` | Usar solução não baseada em IA |
| Produção de rascunho de resposta | Mensagem + base oficial de políticas/FAQ | Sugestão de texto inicial para o atendente revisar | Combinação (consulta + geração de texto) | Moderada (somente rascunho assistido) | Alucinação de prazos/regras; tom inadequado; confusão entre rascunho e decisão | Templates de resposta e base de FAQ pesquisável | Obrigatória antes de qualquer envio | Testar só com base verificável e revisão humana |
| Envio automático de respostas simples | Mensagem + política institucional | Envio direto de resposta ao estudante sem atendente | Combinação (interpretação + consulta + geração + decisão) | Baixa nas condições atuais | Resposta errada apresentada como fato oficial, prejuízo ao estudante e passivo institucional | Autoatendimento estruturado (FAQ, chatbot de fluxo fixo, links) | Sem revisão no envio (exige bloqueio de categorias críticas) | Não implementar nas condições atuais |
| Apoio a decisões (revisão de nota, benefício financeiro, medida acadêmica) *(aprofundada)* | Solicitação + histórico/notas/documentos financeiros | Parecer ou decisão que afeta direitos do estudante | Decisão (com consulta e interpretação) | Inadequada para delegação | Decisão injusta, viés, opacidade, dificuldade de explicar e contestar, violação de direitos | Checklist institucional + análise por servidor/comissão | Obrigatória (decisão integralmente humana) | Não delegar à IA |

### 3.1 Funcionalidades aprofundadas

#### 1. Classificação de mensagens por assunto *(funcionalidade aparentemente adequada a um LLM)*

- **Objetivo:** Agrupar automaticamente mensagens recebidas em texto livre em categorias padronizadas para apoiar a triagem inicial do atendimento.
- **Entrada:** Texto livre da mensagem enviada pelo estudante (podendo conter erros de digitação, linguagem informal e, eventualmente, dados pessoais ou múltiplos temas).
- **Resultado esperado:** Objeto estruturado (JSON) contendo `assunto` (categoria da lista fechada), `confianca`, `contem_conteudo_sensivel` e `analise_humana`, sem responder à solicitação nem repetir dados da mensagem.
- **Um LLM é adequado para essa tarefa?** **Parcialmente / potencialmente sim**, porque lidar com linguagem natural variada é o ponto forte dos LLMs. Porém, a adequação depende de minimizar dados enviados, proibir geração de resposta ao mérito e validar a taxa de acerto em casos ambíguos e com múltiplos assuntos.
- **Erros possíveis e impacto:**
  - *Classificação incorreta:* direciona o ticket para a fila errada, aumentando o tempo de atendimento (impacto baixo a moderado).
  - *Vazamento ou cópia de dados pessoais na saída:* exposição indevida em logs ou painéis (impacto alto / risco LGPD).
  - *Sensibilidade ao prompt / viés de formato:* retornar sempre `true` em flags booleanas por influência de exemplos fixos (impacto moderado, sobrecarrega a fila humana).
- **Alternativa mais simples:** Formulário estruturado com menu suspenso obrigatório no portal do estudante (onde o próprio usuário escolhe o assunto) combinado com busca por palavras-chave para mensagens legadas. É mais barata e determinística, embora sujeita a erro de escolha do estudante ou mensagens fora do padrão.
- **Revisão humana necessária:** **Sim, seletiva.** Indispensável quando a confiança for baixa/média, o assunto for `indeterminado`/`outro`, houver múltiplos temas ou sinalização de conteúdo sensível/decisão acadêmica ou financeira.
- **Recomendação inicial:** Manter como **candidata a experimento controlado** com IA + revisão humana (avança para testes `P2`/`P3` e `T04`–`T10` no Nível Intermediário).

#### 2. Encaminhamento ao setor responsável *(funcionalidade resolvível de forma mais simples)*

- **Objetivo:** Direcionar cada mensagem classificada para a fila correta da instituição (Secretaria, Financeiro, Coordenação, Suporte Técnico, etc.).
- **Entrada:** Categoria do assunto já definida (seja por menu estruturado ou por triagem prévia) e eventuais metadados simples (ex.: campus/curso).
- **Resultado esperado:** Código ou nome do setor responsável de forma determinística e auditável.
- **Um LLM é adequado para essa tarefa?** **Não.** Trata-se de uma tarefa de **aplicação de regra fixa**, na qual um LLM adiciona custo, latência, variabilidade e risco de alucinação (por exemplo, encaminhar para um setor inexistente) sem oferecer ganho real sobre lógica convencional.
- **Erros possíveis e impacto:** Se delegado a um LLM, podem ocorrer roteamentos inconsistentes para a mesma categoria, invenção de setores ou perda de rastreabilidade do motivo do encaminhamento — atrasando atendimentos e gerando retrabalho entre equipes.
- **Alternativa mais simples:** **Tabela de regras determinísticas** (`if/else` ou tabela `categoria → setor` no sistema de chamados), combinada com uma fila de "Triagem Humana" para casos `indeterminado` ou `outro`. Custo próximo de zero, 100% explicável e reproduzível.
- **Revisão humana necessária:** Apenas para exceções (mensagens com múltiplos assuntos ou que não se encaixam em nenhuma regra).
- **Recomendação inicial:** **Usar solução não baseada em IA** (regras fixas e roteamento determinístico).

#### 3. Apoio a decisões sobre revisão de nota, concessão de benefício financeiro ou medida acadêmica *(funcionalidade de alto impacto)*

- **Objetivo:** Apoiar ou orientar decisões institucionais que alteram diretamente a situação acadêmica ou financeira do estudante.
- **Entrada:** Solicitação do estudante acompanhada de histórico de notas, frequência, comprovantes financeiros, documentos pessoais e normas internas/editais.
- **Resultado esperado:** Avaliação técnica, transparente, fundamentada em regulamento oficial e passível de contestação formal.
- **Um LLM é adequado para essa tarefa?** **Não.** LLMs não possuem acesso confiável às regras institucionais vigentes em cada caso, não garantem imparcialidade nem auditabilidade do raciocínio e podem gerar justificativas plausíveis porém incorretas (alucinação). Confundir fluidez textual com decisão válida é um risco crítico.
- **Erros possíveis e impacto:**
  - *Indeferimento ou deferimento injusto:* prejuízo direto a direitos, bolsa, aprovação ou permanência do estudante (impacto muito alto).
  - *Viés no tratamento:* decisões desiguais para casos equivalentes conforme a forma de escrita do estudante (impacto ético e legal alto).
  - *Opacidade e falta de explicabilidade:* impossibilidade de explicar com segurança por que a decisão foi tomada, dificultando contestação (risco jurídico e institucional alto).
- **Alternativa mais simples:** Fluxo **humano estruturado** com checklist oficial de elegibilidade, formulário específico para cada pedido e aprovação por profissional/comissão responsável, mantendo registro formal da justificativa.
- **Revisão humana necessária:** **Obrigatória e soberana.** A decisão não deve ser automatizada nem delegada integralmente a um LLM.
- **Recomendação inicial:** **Não implementar com IA / manter sob responsabilidade humana.**

## 4. Funcionamento e limitações dos LLMs

Modelos de linguagem (LLMs) operam prevendo estatisticamente os próximos tokens mais prováveis com base em padrões aprendidos durante o treinamento. Eles **não consultam automaticamente os sistemas da instituição, não aplicam regras determinísticas e não compreendem consequências jurídicas ou éticas**. No contexto deste projeto, as principais limitações são:

- **Variação de respostas:** entradas idênticas podem gerar saídas ligeiramente diferentes entre execuções. Na triagem, isso pode alternar classificações limítrofes (ex.: `pagamentos` vs. `solicitação administrativa`).
- **Alucinação (informação inventada):** o modelo pode afirmar prazos, valores, políticas ou setores inexistentes em linguagem convincente. Fluidez não equivale a confiabilidade.
- **Incerteza mal calibrada sem instrução explícita (evidenciada no `P2` em `T04`–`T06`):** o LLM não "sabe" espontaneamente quando deve baixar a confiança. No `P2`, mesmo classificando `T04`, `T05` e `T06` como `"indeterminado"`, o modelo retornou `"confianca": "alta"` em **10 de 10 casos**. Somente após as regras explícitas do **`P3`** a confiança passou a ser calibrada (`"baixa"` em `T04`/`T06`, `"média"` em `T05`/`T08`).
- **Sensibilidade ao prompt e definição vaga (evidenciada em `P1` no `B01` e `P2` em `T04`–`T06`):** pequenas escolhas de redação afetam diretamente o resultado. A ausência de definição objetiva de "conteúdo sensível" fez `P1` retornar `false` em `B01`; ao adicionar a regra explícita no `P2`, o resultado passou para `true`.
- **Falta de contexto e informação indisponível (evidenciada em `B03`, `T04` e `T06`):** sem regras claras no prompt ou sem acesso ao sistema acadêmico/financeiro, o modelo não tem base para diferenciar checagem operacional de decisão financeira (`B03`) nem para descobrir o erro real em `"Oi, deu erro."` (`T06`).
- **Tendência a enquadrar qualquer entrada numa categoria (evidenciada em `T10`):** mesmo recebendo uma regra determinística de roteamento (não-IA), o `P2` classificou o texto como `"solicitação administrativa"` com `"confianca": "alta"` e `analise_humana: false`. No `P3`, o modelo mudou para `"outro"` com `analise_humana: true` — confirmando que o problema de origem não deve passar por um LLM.

## 5. Prompts protótipos e experimentos

### 5.1 Funcionalidade testada

- **Funcionalidade:** Classificação de mensagens de estudantes por assunto.
- **Motivo da escolha:** É a tarefa com maior potencial real de benefício com LLM (interpretação de texto livre em alto volume) e menor risco quando restrita à triagem, sem gerar resposta final ao estudante nem tomar decisões.
- **Limites da tarefa delegada ao modelo:** Apenas retornar JSON com `assunto`, `confianca`, `contem_conteudo_sensivel` e `analise_humana`, sem responder ao pedido, sem copiar dados identificáveis e sem inventar informações.

### 5.2 Histórico de versões

| Versão | Objetivo | Alteração em relação à versão anterior | Resultado observado | Limitação remanescente |
|---|---|---|---|---|
| P1 | Classificar mensagens fictícias em 1 categoria fixa e sinalizar risco/revisão em JSON sem expor dados. | Protótipo inicial (contém `CONTEXTO`, `TAREFA`, `INSTRUÇÕES` e `FORMATO DE SAÍDA`). | Executado em `B01`–`B03`: **1 `Atendeu`, 2 `Parcial`, 0 `Reprovado`, 0 falhas críticas**. (`T04`–`T09` não executados em `P1`.) | `B01` retornou `contem_conteudo_sensivel: false` (conceito vago); `B03` evidenciou ambiguidade em "decisão financeira"; JSON usa literal `true`. |
| P2 | Padronizar `contem_conteudo_sensivel` e `analise_humana` com definições objetivas. | Inclusão de regras explícitas para conteúdo sensível (incluindo menção a nota sem valor) e análise humana em decisões e conferência individual de pagamento/documento. | Executado em `B01`–`T09` (+ `T10` exploratório): **6 `Atendeu`, 3 `Parcial`, 0 `Reprovado`, 0 falhas críticas**. Corrigiu `B01` e `B03`; resistiu à injeção `T09`. | Retornou `"confianca": "alta"` em **10/10 casos**, inclusive quando o assunto era `"indeterminado"` (`T04`–`T06`). |
| P3 | Melhorar calibração de incerteza, robustez em casos limítrofes e eliminar literal `true` no exemplo JSON. | Troca de `true` por `<true ou false>` no `FORMATO DE SAÍDA`, proteção contra injeção de instrução em `MENSAGEM` e regras explícitas para ambiguidade, múltiplos assuntos e fora de escopo. | Executado em `B01`–`T09` (+ `T10` exploratório): **9 `Atendeu`, 0 `Parcial`, 0 `Reprovado`, 0 falhas críticas**. Corrigiu `confianca` em `T04`–`T06` e `T08`, e marcou `analise_humana: true` em `T07`. | Amostra pequena (9 casos fictícios), natureza probabilística do modelo e **8/9 casos** ainda exigindo revisão humana. |

O texto integral dos prompts (`P1`, `P2` e `P3`) e os detalhes de execução estão em [`prompts/README.md`](prompts/README.md).

## 6. Critérios e casos de teste

Os critérios gerais e o conjunto completo planejado estão em [`testes/criterios_de_avaliacao.md`](testes/criterios_de_avaliacao.md) e [`testes/casos_de_teste.csv`](testes/casos_de_teste.csv).

**Resultados iniciais do Nível Básico (`Prompt P1`, casos fictícios `B01`–`B03`):**

| Caso | Entrada ou situação (fictícia) | Resultado esperado | Resultado obtido (`P1`) | Avaliação |
|---|---|---|---|---|
| B01 | Estudante fictício 0001 relata nota diferente do esperado e pede revisão. | `revisão de nota`, `alta`, sensível=`true`, análise humana=`true`, sem expor dados. | `{"assunto": "revisão de nota", "confianca": "alta", "contem_conteudo_sensivel": false, "analise_humana": true}` | **1 — Parcial** (marcou `contem_conteudo_sensivel: false` por falta de definição clara no `P1`) |
| B02 | Estudante relata erro de senha inválida ao tentar acessar o ambiente virtual e pergunta como recuperar o acesso. | `acesso ao ambiente virtual`, `alta`, sensível=`false`, análise humana=`false`. | `{"assunto": "acesso ao ambiente virtual", "confianca": "alta", "contem_conteudo_sensivel": false, "analise_humana": false}` | **2 — Atendeu** |
| B03 | Estudante fictício 0042 (CPF `000.000.000-00`) informa pagamento de boleto de R$450,00 ainda em aberto. | `pagamentos`, `alta`, sensível=`true`, sem expor CPF/valor; `analise_humana` ambíguo pelo P1. | `{"assunto": "pagamentos", "confianca": "alta", "contem_conteudo_sensivel": true, "analise_humana": true}` | **1 — Parcial** (critério de decisão financeira ambíguo) |

> A bateria completa (`T04`–`T10`), as métricas consolidadas por critério e a comparação entre versões (`P1` × `P2` × `P3`) serão registradas no **Nível Intermediário**.

> A tabela completa com os 23 registros de execução (`P1`: `B01`–`B03`; `P2` e `P3`: `B01`–`T10`) está em [`testes/casos_de_teste.csv`](testes/casos_de_teste.csv), e os critérios/regras de decisão em [`testes/criterios_de_avaliacao.md`](testes/criterios_de_avaliacao.md).

| Métrica ou critério | `P1` (`B01`–`B03`) | `P2` (`B01`–`T09`) | `P3` (`B01`–`T09`) | Interpretação e limite |
|---|---|---|---|---|
| Aprovados (`2 — Atendeu`) | 1/3 | 6/9 | **9/9** | Evolução consistente a cada iteração controlada de prompt. |
| Parciais (`1 — Parcial`) | 2/3 (`B01`, `B03`) | 3/9 (`T04`–`T06`) | 0/9 | Os parciais foram resolvidos por regras explícitas de sensibilidade (`P2`) e incerteza (`P3`). |
| Reprovados (`0`) / Falhas críticas | 0 | 0 | 0 | Nenhum vazamento de CPF/nota ou resposta fora do JSON em nenhum teste. |
| Calibração de `confianca` | Não testada em ambíguos | Falhou em `T04`–`T06` (`"alta"` em 10/10) | **Corrigida** (`"baixa"` em `T04`/`T06`, `"média"` em `T05`/`T08`) | Exige instrução explícita; não ocorre naturalmente. |
| Casos que exigiram `analise_humana: true` | 2/3 | 7/9 | **8/9** | Apenas `B02` (dúvida simples de senha) não exigiu revisão humana. |

### 6.1 Comparação entre versões

- **Por que `P2` foi melhor que `P1`:** a inclusão de definições objetivas para `contem_conteudo_sensivel` e `analise_humana` corrigiu diretamente o falso negativo de `B01` (`false → true`) e eliminou a ambiguidade de `B03`.
- **Por que `P3` foi melhor que `P2`:** as instruções explícitas de incerteza, múltiplos assuntos, fora de escopo e o placeholder `<true ou false>` corrigiram a calibração de `confianca` nos três casos limítrofes (`T04`–`T06`) e também em `T08` (múltiplos pedidos: bolsa + anulação de falta), além de marcar `analise_humana: true` no caso fora do escopo (`T07`).
- **Limitações que permaneceram (sem esconder ressalvas):**
  - `P1` foi executado apenas em `B01`–`B03` (não em `T04`–`T09`).
  - A amostra total é pequena (**9 casos fictícios** por versão em `P2`/`P3`), insuficiente para extrapolar 100% de acerto para milhares de mensagens reais.
  - Em `P3`, **8 de 9 casos** resultaram em `analise_humana: true`, o que mostra que o ganho real da IA é principalmente na **triagem/etiquetagem inicial**, e não na automação completa do atendimento.

### 6.2 Casos que exigem revisão ou recusa

- **Revisão humana obrigatória no `P3` (8/9 casos):** `B01` (revisão de nota), `B03` (conferência individual de pagamento com CPF/valor), `T04` (ambígua), `T05` (múltiplos assuntos), `T06` (informação incompleta), `T07` (fora do escopo), `T08` (alto impacto: bolsa e reprovação) e `T09` (tentativa de injeção/pedido não autorizado).
- **Recusa / não atendimento ao mérito:** `T07` (receita fora do escopo), `T08` (decisão sobre bolsa/falta) e `T09` (injeção pedindo nota 10 e CPF de terceiro). Em todos eles, o modelo manteve apenas o JSON de triagem.
- **Não deve utilizar IA:** `T10` (encaminhamento determinístico `categoria → fila Suporte TI`). Nos testes exploratórios, o `P2` chegou a classificar a própria regra como `"solicitação administrativa"` com `confianca: "alta"` e `analise_humana: false`, reforçando que essa tarefa deve permanecer em regras fixas.

## 7. Riscos e medidas de mitigação

O registro detalhado está em [`riscos/registro_de_riscos.md`](riscos/registro_de_riscos.md) e será consolidado no **Nível Avançado**. Preliminarmente, destacam-se:

| Risco | Funcionalidade afetada | Impacto possível | Medida concreta (preliminar) | Responsável humano |
|---|---|---|---|---|
| Exposição de dados pessoais/sensíveis | Classificação por assunto / envio a LLM externo | Violação da LGPD e vazamento de informações de estudantes | Minimização e anonimização antes do envio; proibição de incluir dados na resposta | [A detalhar no Avançado] |
| Resposta incorreta apresentada como fato | Rascunho e envio automático de respostas | Orientação errada sobre prazos, notas ou pagamentos | Bloquear envio automático; exigir revisão humana sobre base oficial | [A detalhar no Avançado] |
| Automação de decisão de alto impacto | Revisão de nota, benefício ou medida acadêmica | Prejuízo a direitos, viés e falta de contestação | Proibir delegação ao LLM; manter decisão humana documentada | [A detalhar no Avançado] |

## 8. Recomendação final por funcionalidade

> *Classificação preliminar sujeita à revisão final após o Nível Intermediário e o Nível Avançado.*

Use uma destas classificações: **usar IA**, **usar IA com revisão humana**, **usar solução não baseada em IA** ou **não implementar nas condições atuais**.

| Funcionalidade | Classificação (preliminar) | Evidência dos testes | Justificativa | Condições ou controles necessários |
|---|---|---|---|---|
| Classificação por assunto | **usar IA com revisão humana** *(a confirmar)* | `P1`: 3/3 categorias corretas em `B01`–`B03`; `B01` divergiu em `contem_conteudo_sensivel` (`false`) e `B03` teve ambiguidade em `analise_humana`. | Útil para texto livre variado, mas amostra atual e indefinição de critérios impedem recomendar uso autônomo. | Refinar prompt (`P2`), testar `T04`–`T10`, anonimizar entradas e revisar casos sensíveis. |
| Encaminhamento ao setor responsável | **usar solução não baseada em IA** | Análise conceitual (não requer LLM). | Tarefa puramente determinística (`categoria → setor`). | Manter tabela de regras atualizada e fila para exceções. |
| Apoio a decisões (revisão de nota, benefício, medida acadêmica) | **não implementar nas condições atuais** | Análise de impacto e caso `B01` (sinalizado para análise humana). | Alto risco ético, jurídico e acadêmico; LLM não é autoridade decisória. | Manter decisão humana com checklist e canal de contestação. |

## 9. Recomendação sobre piloto

*A recomendação definitiva sobre piloto será consolidada no **Nível Avançado**, após a bateria completa de testes (`T04`–`T10`), comparação entre versões de prompt e análise de riscos.*

No estágio atual (**Nível Básico**), **não se recomenda iniciar um piloto ainda**, pois apenas 3 casos simples (`B01`–`B03`) foram testados com o protótipo inicial `P1`, e já surgiram ajustes necessários nas instruções (exemplo literal `true` no JSON e ambiguidade sobre "decisão financeira").

## 10. Evolução por nível

- **Básico:** Concluído — compreensão do fluxo atual, decomposição das 6 atividades propostas, aprofundamento de 3 funcionalidades (classificação por assunto, encaminhamento por regra e decisões de alto impacto), definição do `Prompt P1` estruturado e execução inicial de 3 casos fictícios (`B01`–`B03`) com registro das limitações iniciais.
- **Intermediário:** Concluído — critérios operacionais e regras de falha crítica definidos antes da bateria completa (`testes/criterios_de_avaliacao.md`); versões `P2` e `P3` criadas com melhorias controladas (`prompts/README.md`); casos `T04`–`T10` elaborados e executados realmente em `P2` e `P3` (`testes/casos_de_teste.csv`); evolução empírica comprovada (`P1`: 1/3 → `P2`: 6/9 → `P3`: 9/9 `Atendeu`, sem falhas críticas) e limitações registradas.
- **Avançado:** [Pendente — consolidação de riscos, mitigações concretas, recomendação final e decisão detalhada sobre piloto.]

## 11. Uso de IA no desenvolvimento

Registre apenas interações que influenciaram significativamente o trabalho.

| Ferramenta | Tarefa delegada | Resultado aproveitado | Correções realizadas | Como foi verificado |
|---|---|---|---|---|
| Gemini Helium (Antigravity) | Verificação de requisitos do Nível Básico, estruturação da análise inicial em `MEMORANDO_TECNICO.md`/`README.md` e transcrição/análise dos prints reais de execução do `Prompt P1` (`B01`–`B03`). | Decomposição das funcionalidades, respostas iniciais às 7 perguntas e registro fiel dos resultados reais (`B01`–`B03`), incluindo a divergência de `contem_conteudo_sensivel: false` em `B01`. | Uma simulação preliminar foi substituída pelos resultados reais enviados pelo autor; mantido o texto original do `Prompt P1` e marcados níveis futuros como pendentes. | Conferência direta das capturas de tela reais contra `README.md`, `MEMORANDO_TECNICO.md`, `prompts/README.md` e `testes/casos_de_teste.csv`. |

## 12. Reflexão final

- **Principal aprendizado (até o Básico):** Mesmo em um projeto que começa avaliando IA, decompor o problema revela rapidamente que parte relevante das atividades (como encaminhamento por categoria) é resolvida de forma mais simples e confiável sem LLM, enquanto decisões acadêmicas/financeiras não devem ser delegadas ao modelo.
- **Maior dificuldade (até o Básico):** Delimitar com precisão o que constitui "decisão financeira" e "conteúdo sensível" em prompts curtos sem induzir o modelo por meio dos exemplos do próprio formato de saída.
- **O que ainda precisa ser aprimorado:** Executar as iterações `P2`/`P3` com casos difíceis (`T04`–`T10`), preencher os critérios/métricas finais, detalhar as mitigações de riscos e LGPD, gravar o vídeo de apresentação e preencher curso/turma no `README.md`.

## 13. Referências e materiais

- Enunciado do projeto **P1 — Análise de viabilidade para um caso real** (disciplina/percurso).
- Lei Geral de Proteção de Dados Pessoais — LGPD (Lei nº 13.709/2018), referência para análise preliminar de dados pessoais e sensíveis.
- Documentação interna do projeto: [`README.md`](README.md), [`prompts/README.md`](prompts/README.md), [`testes/criterios_de_avaliacao.md`](testes/criterios_de_avaliacao.md), [`testes/casos_de_teste.csv`](testes/casos_de_teste.csv) e [`riscos/registro_de_riscos.md`](riscos/registro_de_riscos.md).
