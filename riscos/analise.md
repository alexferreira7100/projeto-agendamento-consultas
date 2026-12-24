# Análise qualitativa dos riscos do projeto

**Projeto:** Aplicativo móvel de agendamento de consultas médicas  
**Fase:** Desenvolvimento intermediário  
**Equipe:** 4 desenvolvedores e 1 tester  
**Dependência crítica:** Integração com sistema externo de prontuário.

## 1. Critérios da análise

A análise é qualitativa e considera os 14 riscos identificados anteriormente. As classificações são estimativas gerenciais, não frequências medidas.

- **Probabilidade (P):** Baixa (B), quando depende de condições menos evidentes; Média (M), quando há condições plausíveis de ocorrência; Alta (A), quando já existem sinais ou fatores fortes de exposição.
- **Impacto (I):** Baixo (B), quando o efeito é localizado e facilmente absorvido; Médio (M), quando exige correções ou replanejamento pontual; Alto (A), quando compromete marcos relevantes, qualidade, segurança ou operação; Crítico (C), quando pode impedir a entrega ou causar consequências graves para dados sensíveis e continuidade do serviço.
- **Prioridade:** **Muito alta** para impacto crítico com probabilidade média ou alta, ou impacto alto com probabilidade alta; **Alta** para impacto crítico com probabilidade baixa ou impacto alto com probabilidade média; **Média** para as demais combinações apresentadas. A prioridade indica a ordem sugerida de atenção, não um cálculo estatístico.

## 2. Análise estruturada dos riscos

| ID | Risco | P | I | Prioridade | Impactos possíveis no projeto | Fatores condicionantes da ocorrência |
|---|---|:---:|:---:|---|---|---|
| R01 | Falha na integração com o prontuário | A | C | **Muito alta** | Bloqueio de funcionalidades essenciais, reprovação na homologação, adiamento da entrega e aumento de custos de correção. | Instabilidade já observada; disponibilidade da API; falhas de rede; comportamento imprevisível das respostas; ausência de ambiente de testes confiável. |
| R02 | Incompatibilidade por mudanças na API externa | A | A | **Muito alta** | Quebra de contratos de integração, necessidade de refatoração, falhas em produção e atraso de testes. | Mudanças recentes no sistema externo; versionamento insuficiente; falta de aviso prévio; alterações de autenticação, endpoints ou esquemas de dados. |
| R03 | Atraso por documentação insuficiente da API | A | A | **Muito alta** | Mais tempo de investigação, implementação incorreta, retrabalho e prolongamento do caminho crítico. | Documentação incompleta; exemplos desatualizados; baixa disponibilidade de suporte técnico; requisitos de integração ambíguos. |
| R04 | Expansão não controlada do escopo | A | A | **Muito alta** | Consumo da capacidade restante, postergação de entregas, aumento de esforço e perda de previsibilidade. | Solicitações recentes dos stakeholders; falta de critérios de aceite estáveis; ausência de avaliação formal de impacto e priorização de mudanças. |
| R05 | Retrabalho em funcionalidades já implementadas | A | A | **Muito alta** | Reabertura de tarefas concluídas, defeitos de regressão e redução do tempo disponível para funcionalidades pendentes. | Mudanças no fluxo de agendamento; acoplamento entre telas, serviços e regras; cobertura limitada de testes automatizados. |
| R06 | Atraso no cronograma | A | A | **Muito alta** | Descumprimento de marcos e da data prevista, possível necessidade de renegociar escopo ou prazo. | Estimativas iniciais pressionadas; dependências externas; retrabalho; capacidade fixa de quatro desenvolvedores e um tester. |
| R07 | Sobrecarga e queda de produtividade da equipe | A | A | **Muito alta** | Aumento de erros, menor produtividade, acúmulo de pendências e risco de afastamentos ou rotatividade. | Aumento de carga já relatado; demandas simultâneas; urgências de integração; concentração de conhecimento em poucas pessoas. |
| R08 | Gargalo de testes e qualidade | A | A | **Muito alta** | Defeitos não detectados, atraso na homologação e liberação de versões insuficientemente validadas. | Apenas um tester; crescimento dos cenários de teste; mudanças frequentes; pouca automação; correções próximas da entrega. |
| R09 | Defeitos no agendamento | M | A | **Alta** | Consultas duplicadas ou inválidas, indisponibilidade de horários, insatisfação de pacientes e equipes médicas. | Regras de negócio em mudança; concorrência de reservas; validações inconsistentes entre aplicativo e servidor; testes de casos-limite insuficientes. |
| R10 | Inconsistência de dados entre sistemas | M | C | **Muito alta** | Divergências entre registros, falhas operacionais, necessidade de conciliação manual e possível comprometimento da confiabilidade das informações. | Timeouts; reenvios sem idempotência; sincronização assíncrona; tratamento inadequado de falhas parciais; instabilidade da API. |
| R11 | Exposição de dados pessoais e de saúde | M | C | **Muito alta** | Incidente de segurança, perda de confiança, interrupções para resposta ao incidente e possíveis consequências legais e regulatórias, inclusive relacionadas à LGPD. | Controle de acesso frágil; credenciais expostas; tráfego ou armazenamento inadequados; logs com dados sensíveis; testes de segurança insuficientes. |
| R12 | Falha no envio de notificações | M | M | **Média** | Faltas a consultas, desencontros de informação, chamados de suporte e experiência ruim para usuários. | Dependência de serviços de envio; permissões de notificação; filas de processamento; mudanças de agenda sem atualização de mensagens. |
| R13 | Dependência excessiva do fornecedor externo | A | A | **Muito alta** | Bloqueio de correções, aumento do tempo de resolução e perda de controle sobre entregas críticas. | Ausência de SLA ou canal de escalonamento efetivo; documentação e ambiente controlados pelo fornecedor; mudanças unilaterais. |
| R14 | Homologação ou entrega inviabilizada | M | C | **Muito alta** | Impossibilidade de obter aceite final ou disponibilizar o aplicativo, mesmo com módulos internos concluídos. | Integração definida como requisito obrigatório; ausência de solução alternativa aceita; falhas persistentes nos testes ponta a ponta; critérios de aceite não cumpridos. |

## 3. Explicação dos impactos por dimensão

### Prazo e capacidade
R03, R04, R05, R06, R07, R08 e R13 podem prolongar o desenvolvimento e a homologação. O efeito é cumulativo: novas regras geram retrabalho, enquanto problemas de integração consomem tempo da mesma equipe já sobrecarregada. Como há apenas um tester, o volume adicional de correções também pode criar fila na validação.

### Escopo e custos
R02, R04 e R05 podem exigir revisão do escopo e do esforço planejado. Mesmo sem orçamento informado, mais horas de desenvolvimento, suporte e testes representam pressão sobre recursos e podem exigir replanejamento ou negociação de entregas.

### Qualidade e operação
R08, R09, R10 e R12 podem afetar diretamente a confiabilidade do agendamento: horários incorretos, dados divergentes e comunicação falha com pacientes. Esses problemas podem gerar retrabalho operacional e reduzir a aceitação do produto.

### Segurança e conformidade
R11 merece atenção especial porque dados de saúde são dados pessoais sensíveis no contexto da LGPD. Um incidente pode produzir impactos superiores aos de um defeito funcional comum, exigindo contenção, investigação e medidas de resposta.

### Viabilidade da entrega
R01 e R14 representam a principal ameaça à conclusão do projeto. A integração com o prontuário é requisito crítico: concluir cadastro, agenda e notificações não será suficiente se os fluxos integrados indispensáveis não funcionarem nos critérios de aceite.

## 4. Fatores condicionantes transversais e relações entre riscos

1. **Dependência externa e pouca previsibilidade:** mudanças na API e documentação insuficiente elevam R02 e R03, aumentando a chance de R01, R10, R13 e R14.
2. **Volatilidade de requisitos:** novas validações elevam R04 e R05 e podem introduzir defeitos de agendamento (R09), com reflexos em R06 e R08.
3. **Capacidade limitada:** quatro desenvolvedores e um tester reduzem a margem para absorver incidentes e alterações, agravando R06, R07 e R08.
4. **Cobertura e ambiente de testes:** ausência de testes automatizados, massa de testes representativa ou ambiente externo estável pode amplificar R08, R09, R10 e R14.
5. **Arquitetura e resiliência da integração:** falta de timeouts adequados, retentativas controladas, idempotência e observabilidade pode elevar R01 e R10.
6. **Governança e comunicação:** critérios de aceite ambíguos, decisões tardias e falta de compromisso de suporte do fornecedor aumentam a exposição a R04, R13 e R14.

## 5. Síntese gerencial

**Atenção imediata:** R01, R02, R03, R13 e R14 formam o conjunto de riscos diretamente relacionado à dependência crítica do prontuário. Em paralelo, R04 a R08 exigem atenção porque a equipe já relata sobrecarga e mudanças de requisitos.

**Riscos de consequência potencialmente grave:** R10 e R11 merecem acompanhamento prioritário mesmo sem evidência de ocorrência, devido à integridade dos registros e à proteção de dados de saúde.

**Limite da avaliação:** as probabilidades e os impactos são julgamentos preliminares baseados exclusivamente no cenário descrito. Devem ser reavaliados à luz de evidências como histórico de falhas da API, alterações aprovadas, velocidade real da equipe, resultados de testes e critérios formais de aceite. Esta análise não substitui a definição posterior de respostas, responsáveis e indicadores de monitoramento.