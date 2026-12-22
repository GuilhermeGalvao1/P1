# P1 — Análise de viabilidade para um caso real

> **Status:** Nível Básico concluído (análise inicial, decomposição de 6 atividades, aprofundamento de 3 funcionalidades, `Prompt P1` e 3 testes fictícios `B01`–`B03`). As etapas de Nível Intermediário e Avançado permanecem abertas para consolidação incremental.

## Resumo

Este projeto analisa a viabilidade técnica, operacional e ética do uso de inteligência artificial (LLMs) no atendimento de uma instituição de ensino digital que recebe milhares de mensagens mensais sobre matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas.

O objetivo do projeto é decompor o fluxo de atendimento em atividades menores, comparar o uso de LLMs com alternativas mais simples (regras, formulários, FAQ e processo humano), testar prompts protótipos com mensagens fictícias e produzir uma recomendação técnica fundamentada por funcionalidade.

**Autor(a):** Guilherme Galvão Serra Silva  
**Curso/turma:** [preencher curso ou turma]  
**Período:** dezembro/2026 (Nível Básico registrado em 22/12/2026)

## Pergunta orientadora

> Esse problema deveria realmente ser resolvido com inteligência artificial?

## Escopo e cuidados

- Este é um projeto de análise e experimentação; não será desenvolvido nem implantado o sistema completo.
- Utilize apenas mensagens fictícias ou adequadamente anonimizadas.
- Não envie dados reais de estudantes a ferramentas externas.
- Não automatize decisões acadêmicas ou financeiras.

## Funcionalidades analisadas

| Funcionalidade | Nível de análise | Alternativa sem IA | Recomendação atual (Básico) |
|---|---|---|---|
| Classificação de mensagens por assunto | Aprofundada | Formulário estruturado / menu de categorias / busca por palavras-chave | Candidata a teste com IA e revisão humana (sujeita aos testes do Intermediário) |
| Identificação da prioridade da solicitação | Inicial | Regras fixas por tipo de assunto e prazo (SLA) | Aprofundar se necessário; tende a solução baseada em regras |
| Encaminhamento ao setor responsável | Aprofundada | Tabela fixa de mapeamento (`categoria → setor`) e roteamento por menu | Usar solução não baseada em IA |
| Produção de rascunho de resposta | Inicial | Templates de resposta e base de FAQ pesquisável | Candidata secundária com revisão humana obrigatória |
| Envio automático de respostas simples | Inicial | FAQ / autoatendimento com links e respostas fixas pré-aprovadas | Não automatizar sem validação rigorosa (alto risco de resposta errada como fato) |
| Apoio a decisões (revisão de nota, benefício financeiro ou medida acadêmica) | Aprofundada | Processo humano com checklist institucional e regras documentadas | Não delegar à IA / manter decisão humana obrigatória |

## Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| [`MEMORANDO_TECNICO.md`](MEMORANDO_TECNICO.md) | Análise e recomendação técnica final |
| [`prompts/README.md`](prompts/README.md) | Prompts protótipos e histórico de versões |
| [`testes/casos_de_teste.csv`](testes/casos_de_teste.csv) | Casos fictícios, resultados esperados e observados |
| [`testes/criterios_de_avaliacao.md`](testes/criterios_de_avaliacao.md) | Critérios e escala de avaliação |
| [`riscos/registro_de_riscos.md`](riscos/registro_de_riscos.md) | Riscos, impactos, controles e responsáveis |

## Ferramentas

- **Modelo / interface de execução:** Gemini Helium (via Antigravity) para as execuções iniciais do `Prompt P1` nos casos `B01`–`B03`.
- **Ambiente de documentação:** Markdown e CSV em repositório Git local.
- **Outras ferramentas:** Nenhuma integração com APIs externas, bancos de dados ou sistemas acadêmicos reais.

## Como reproduzir os testes

1. Consulte os critérios em [`testes/criterios_de_avaliacao.md`](testes/criterios_de_avaliacao.md).
2. Use somente as mensagens fictícias de [`testes/casos_de_teste.csv`](testes/casos_de_teste.csv) (no Nível Básico, casos `B01`, `B02` e `B03`).
3. Copie o texto integral do `Prompt P1` em [`prompts/README.md`](prompts/README.md) e substitua o bloco `MENSAGEM` pelo texto de cada caso.
4. Execute em uma interface de LLM sem fornecer dados reais e registre a saída JSON obtida, a avaliação e as observações no CSV e na tabela resumo de [`prompts/README.md`](prompts/README.md).

**Observação:** Os testes iniciais do Nível Básico (`B01`–`B03`) foram realizados manualmente com dados 100% fictícios, sem script automatizado. Como modelos de linguagem são probabilísticos, pequenas variações de saída podem ocorrer em novas execuções.

## Memorando técnico

- [Abrir o memorando técnico](MEMORANDO_TECNICO.md)

## Vídeo

[Adicionar link para o vídeo]

## Marcos do projeto

- [x] Básico — tag/release `p1-basico`
- [ ] Intermediário — tag/release `p1-intermediario`
- [ ] Avançado — tag/release `p1-avancado`

## Uso de IA no desenvolvimento

As interações com IA que influenciaram significativamente o trabalho serão registradas no memorando, incluindo tarefa delegada, resultado aproveitado, correções e forma de verificação.
