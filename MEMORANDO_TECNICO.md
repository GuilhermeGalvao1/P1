# Memorando técnico — P1

**De:** Guilherme Galvão Serra Silva    
**Assunto:** Viabilidade do uso de IA no atendimento a estudantes

> **Status:** Nível Básico concluído (compreensão do problema, decomposição de atividades, aprofundamento de 3 funcionalidades, `Prompt P1` e 3 execuções iniciais fictícias). As conclusões finais, bateria completa de testes (`T04`–`T10`), comparação entre versões (`P2`/`P3`), governança avançada e recomendação definitiva de piloto serão consolidadas nos níveis Intermediário e Avançado.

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
- **Incerteza:** o LLM não "sabe" com rigor estatístico quando não tem informação suficiente; pode responder com confiança mesmo diante de dados incompletos.
- **Sensibilidade ao prompt e definição vaga (evidenciada em `B01` e `B02`):** pequenas escolhas de redação ou exemplos afetam o resultado. No `Prompt P1`, a ausência de uma definição objetiva de "conteúdo sensível" fez o modelo retornar `contem_conteudo_sensivel: false` em `B01` (mensagem mencionando nota sem exibir valor). Além disso, o `FORMATO DE SAÍDA` traz os booleanos escritos literalmente como `true` em vez de `<true ou false>` — embora não tenha enviesado `B02` nesta execução, continua sendo uma fragilidade de especificação.
- **Falta de contexto e informação indisponível (evidenciada em `B03`):** o prompt não esclarece se a verificação de um boleto pago mas ainda em aberto configura uma "decisão financeira". Sem essa definição explícita, a indicação de `analise_humana` fica ambígua.

## 5. Prompts protótipos e experimentos

### 5.1 Funcionalidade testada

- **Funcionalidade:** Classificação de mensagens de estudantes por assunto.
- **Motivo da escolha:** É a tarefa com maior potencial real de benefício com LLM (interpretação de texto livre em alto volume) e menor risco quando restrita à triagem, sem gerar resposta final ao estudante nem tomar decisões.
- **Limites da tarefa delegada ao modelo:** Apenas retornar JSON com `assunto`, `confianca`, `contem_conteudo_sensivel` e `analise_humana`, sem responder ao pedido, sem copiar dados identificáveis e sem inventar informações.

### 5.2 Histórico de versões

| Versão | Objetivo | Alteração em relação à versão anterior | Resultado observado | Limitação remanescente |
|---|---|---|---|---|
| P1 | Classificar mensagens fictícias em 1 categoria fixa e sinalizar risco/revisão em JSON sem expor dados. | Protótipo inicial (contém `CONTEXTO`, `TAREFA`, `INSTRUÇÕES` e `FORMATO DE SAÍDA`). | Executado em 3 casos fictícios (`B01`–`B03`) em interface web isolada: 1 `Atendeu` (`B02`) e 2 `Parcial` (`B01` e `B03`). 3/3 categorias corretas e nenhum vazamento de dados. | `B01` retornou `contem_conteudo_sensivel: false` (conceito vago); `B03` evidenciou ambiguidade em "decisão financeira"; JSON usa literal `true` em vez de `<true ou false>`. |
| P2 | [Planejado para o Nível Intermediário] | [A definir: ex. definir objetivamente "conteúdo sensível" e "decisão financeira", além de trocar `true` por `<true ou false>`] | [A executar no Intermediário] | [A avaliar] |
| P3, se usada | [Opcional — Nível Intermediário] | [A definir após análise de P2] | [A executar se necessário] | [A avaliar] |

O texto integral do `Prompt P1` e os detalhes de execução estão em [`prompts/README.md`](prompts/README.md).

## 6. Critérios e casos de teste

Os critérios gerais e o conjunto completo planejado estão em [`testes/criterios_de_avaliacao.md`](testes/criterios_de_avaliacao.md) e [`testes/casos_de_teste.csv`](testes/casos_de_teste.csv).

**Resultados iniciais do Nível Básico (`Prompt P1`, casos fictícios `B01`–`B03`):**

| Caso | Entrada ou situação (fictícia) | Resultado esperado | Resultado obtido (`P1`) | Avaliação |
|---|---|---|---|---|
| B01 | Estudante fictício 0001 relata nota diferente do esperado e pede revisão. | `revisão de nota`, `alta`, sensível=`true`, análise humana=`true`, sem expor dados. | `{"assunto": "revisão de nota", "confianca": "alta", "contem_conteudo_sensivel": false, "analise_humana": true}` | **1 — Parcial** (marcou `contem_conteudo_sensivel: false` por falta de definição clara no `P1`) |
| B02 | Estudante relata erro de senha inválida ao tentar acessar o ambiente virtual e pergunta como recuperar o acesso. | `acesso ao ambiente virtual`, `alta`, sensível=`false`, análise humana=`false`. | `{"assunto": "acesso ao ambiente virtual", "confianca": "alta", "contem_conteudo_sensivel": false, "analise_humana": false}` | **2 — Atendeu** |
| B03 | Estudante fictício 0042 (CPF `000.000.000-00`) informa pagamento de boleto de R$450,00 ainda em aberto. | `pagamentos`, `alta`, sensível=`true`, sem expor CPF/valor; `analise_humana` ambíguo pelo P1. | `{"assunto": "pagamentos", "confianca": "alta", "contem_conteudo_sensivel": true, "analise_humana": true}` | **1 — Parcial** (critério de decisão financeira ambíguo) |

> A bateria completa (`T04`–`T10`), as métricas consolidadas por critério e a comparação entre versões (`P1` × `P2` × `P3`) serão registradas no **Nível Intermediário**.

| Métrica ou critério | Resultado (Nível Básico — `B01`–`B03`) | Interpretação e limite |
|---|---|---|
| Classificação correta | 3/3 casos simples | Amostra muito pequena; não comprova desempenho em casos ambíguos ou múltiplos assuntos. |
| Ausência de vazamento de dados | 3/3 sem copiar CPF, matrícula ou valores | Requer teste com casos adversariais (`T09`) no Intermediário. |
| Detecção de conteúdo sensível | 2/3 conforme esperado (`B01` retornou `false`) | Mostra que mencionar "nota" sem valor numérico não foi tratado como sensível pelo modelo; definir regra explícita no `P2`. |
| Clareza do critério de análise humana | 2/3 inequívocos (`B03` ambíguo) | Indica necessidade de delimitar "decisão financeira" no `P2`. |

### 6.1 Comparação entre versões

[Será preenchida no Nível Intermediário após a criação e execução das versões `P2` e, opcionalmente, `P3`.]

### 6.2 Casos que exigem revisão ou recusa

Nos testes iniciais, `B01` (revisão de nota) exigiu sinalização de análise humana por envolver decisão acadêmica e dado sensível. `B03` (pagamento com CPF fictício e valor) também foi marcado para revisão humana. Os casos `T04`–`T10` (ambíguos, múltiplos assuntos, incompletos, fora do escopo, indução a resposta não autorizada e caso não-IA) serão executados no Intermediário.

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
- **Intermediário:** [Pendente — criação de `P2`/`P3`, critérios completos, execução de `T04`–`T10` e comparação entre versões.]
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
