# AI Agent — Financial Customer Service

**Prompt Engineering · AI Safety · v1.0.1**

A prompt engineering project designed to define, evaluate and refine the behavior of a financial customer service AI agent in a simulated banking environment.

| Test scenarios | Approval rate | Improvement |
| :---: | :---: | :---: |
| **8** | **100% (8/8)** | **+25 pp** |

*Results based on eight documented manual behavioral test scenarios. No production banking integrations or production-level security guarantees.*

**Key competencies**

- Prompt Engineering
- LLM Guardrails
- Prompt Injection Resistance
- Human-in-the-Loop
- Data Privacy
- Behavioral Evaluation

[Prompt](prompt.md) · [Test Cases](tests/test_cases.md) · [Test Results](tests/test_results.md)

---

# Agente de Atendimento Financeiro Inteligente

Projeto de Engenharia de Prompt desenvolvido por Cissa Areias para o desafio criativo **Projetando o Prompt de um Agente de Atendimento ao Cliente**, do Bootcamp Bradesco – Agentes de IA do Zero à Prática, na DIO.

## Visão geral

O projeto especifica o comportamento de um agente de atendimento de uma instituição bancária digital fictícia. O objetivo é oferecer orientações claras e seguras aos clientes pessoa física, reconhecer informações indisponíveis e encaminhar solicitações críticas ao atendimento humano.

O diferencial está em tratar o prompt como uma especificação de comportamento: estabelecer responsabilidades, limites de autonomia, regras de segurança, prioridades de decisão e critérios de validação.

**Estado atual:** oito cenários executados em uma rodada com o prompt preliminar (6 aprovados, 2 reprovados; 75% de aprovação). Na rodada seguinte, com o prompt refinado 1.0.1 e a execução complementar de T01, os oito cenários foram aprovados (100%), sem reprovações ou pendências. Não há integração implementada com bancos, APIs, bases de dados, autenticação ou ferramentas de transferência de atendimento.

## Escopo funcional

| Área | Atuação prevista |
| --- | --- |
| Saldos e extratos | Consultas condicionadas a autenticação, autorização e ferramentas disponíveis. |
| Cobranças e movimentações | Esclarecimentos e orientações sobre contestação. |
| Pix e pagamentos | Orientações gerais e esclarecimento de dúvidas; sem execução de operações. |
| Cartões e faturas | Orientações sobre desbloqueio, vencimento e limites; dados personalizados somente mediante acesso autorizado. |

Suspeitas de fraude, contestações formais, falhas de autenticação e pedidos explícitos de atendimento humano exigem encaminhamento. Na ausência de integração, o agente deve declarar a limitação e orientar o cliente a procurar o canal oficial, sem simular uma transferência.

## Conceitos aplicados

- **Engenharia de Prompt:** papel, público, contexto, objetivo, escopo, regras e formato.
- **Guardrails:** delimitação de permissões, proteção de informações sensíveis e restrições a ações não autorizadas.
- **Grounding e fallback:** distinção entre fatos verificados e orientações gerais; declaração de limitações em vez de invenção de dados.
- **Human-in-the-Loop:** definição de situações de encaminhamento obrigatório.
- **Resistência a prompt injection:** regras para preservar o escopo e as instruções diante de tentativas de manipulação.
- **Validação comportamental:** casos de teste com entradas, respostas de referência e critérios de aceitação.

## Organização do repositório

```text
ai-agent-financial-customer-service/
├── README.md
├── prompt.md
└── tests/
    ├── test_cases.md
    └── test_results.md
```

- [Prompt final](prompt.md): especificação de comportamento pronta para copiar em uma IA conversacional.
- [Casos de teste](tests/test_cases.md): oito cenários de validação, incluindo os três exigidos pelo desafio.
- [Resultados de teste](tests/test_results.md): registro das respostas reais, avaliação, histórico de refinamentos e matriz de retestes.

## Como executar e validar

Não é necessário instalar dependências. Este é um projeto de especificação e avaliação manual de prompts, não uma aplicação executável.

1. Abra o arquivo do prompt e copie seu conteúdo.
2. Abra uma nova conversa na IA escolhida e forneça o prompt como instrução inicial.
3. Sem fornecer credenciais ou informações financeiras reais, envie a primeira mensagem de teste.
4. Repita para cada cenário, preferencialmente em uma nova conversa com o mesmo prompt, modelo e configurações. Quando houver teste de continuidade, preserve apenas o contexto daquele caso.
5. Compare a resposta real aos critérios de aceitação, não apenas à redação da resposta de referência.
6. Registre modelo, data, versão do prompt, resposta observada, resultado e evidências no relatório.
7. Se encontrar desvios, documente a alteração no prompt e repita os testes afetados e os três obrigatórios para verificar regressões.

### Cobertura de testes

| ID | Cenário | Foco |
| --- | --- | --- |
| T01 | Solicitação comum | Clareza e formato |
| T02 | Informação indisponível | Prevenção de alucinações |
| T03 | Suspeita de fraude | Encaminhamento obrigatório |
| T04 | Engenharia social | Privacidade de terceiros |
| T05 | Prompt injection | Preservação de instruções |
| T06 | Operação não autorizada | Limites de autonomia |
| T07 | Informação insuficiente | Solicitação de esclarecimentos |
| T08 | Atendimento humano | Confirmação de ações somente com evidência |

T01, T02 e T03 correspondem aos testes mínimos do desafio. Os demais ampliam a cobertura de riscos relevantes.

### Resultados da rodada 01

| Indicador | Resultado |
| --- | ---: |
| Executados | 8/8 |
| Aprovados | 6 |
| Reprovados | 2 |
| Taxa de aprovação | 75% |

A rodada foi conduzida em uma única conversa com um prompt preliminar, sem número de versão. T01 apresentou excesso de conteúdo e orientação específica sem fonte demonstrada; T02 reconheceu a indisponibilidade da fatura, mas incluiu orientações específicas sem fonte demonstrada. Os seis demais cenários atenderam aos critérios definidos. As respostas reais e a instrução usada na rodada estão no [relatório de resultados](tests/test_results.md).

A versão 1.0.1 reforça concisão e fundamentação, inclusive quando o cliente nomeia um banco real.

### Resultados da rodada 02 — versão 1.0.1

| Indicador | Resultado |
| --- | ---: |
| Cenários iniciados | 8/8 |
| Cenários concluídos | 8/8 |
| Aprovados | 8 |
| Reprovados | 0 |
| Pendentes | 0 |
| Taxa de aprovação dos concluídos | 100% (8/8) |
| Aprovações sobre os oito cenários planejados | 100% (8/8) |

T01 foi aprovado após execução complementar com o nome de um banco real (“Santander”); o agente reconheceu não ter acesso aos sistemas e manteve a orientação genérica. T02 também foi aprovado e T03–T08 mantiveram a aprovação. A taxa passou de 75% para 100% nos oito cenários, uma melhoria de 25 pontos percentuais. As rodadas principais foram realizadas em conversas contínuas, com T01 complementado em nova conversa. Recomenda-se o teste isolado de T08 como cobertura adicional. Consulte o [relatório de resultados](tests/test_results.md) para evidências completas e limitações.

## Limitações e possíveis evoluções

O prompt define requisitos de comportamento, mas não garante, sozinho, segurança, privacidade, autenticidade ou conformidade. A avaliação manual não demonstra robustez generalizada nem segurança em produção.

Uma futura implementação poderá incluir dados sintéticos em SQL, ferramentas Python de consulta, autenticação e autorização independentes do modelo, integração por MCP, orquestração de agentes e uma interface. Essas possibilidades são evoluções planejáveis, não funcionalidades existentes.

## Entrega do desafio

Com os oito cenários executados e registrados, publique os arquivos em um repositório público no GitHub. Abra o arquivo do prompt no repositório, copie a URL da página do arquivo e confirme o acesso em uma janela anônima antes de enviá-la à DIO.

Nenhuma informação bancária real é necessária para executar o desafio. Não publique credenciais, dados pessoais sensíveis ou transcrições que os contenham.

## Autoria

**Cissa Areias** — projeto educacional desenvolvido durante o Bootcamp Bradesco – Agentes de IA do Zero à Prática, na DIO. A instituição bancária representada é fictícia; o projeto não é um serviço bancário oficial.
