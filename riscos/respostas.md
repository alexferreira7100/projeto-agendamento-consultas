# Plano de respostas aos riscos prioritários

**Projeto:** Aplicativo móvel para agendamento de consultas médicas  
**Equipe:** 4 desenvolvedores e 1 tester  
**Premissa:** A integração com o prontuário externo é obrigatória para a entrega.

## 1. Critérios de seleção e estratégias

Este plano utiliza os IDs e as prioridades da análise qualitativa anterior (`analise.md`). Abrange os **12 riscos classificados como prioridade muito alta** e os **riscos R09 (alta)** e **R12 (média)**, estes últimos incluídos para registrar respostas às funcionalidades essenciais. A estratégia indicada é a **resposta principal**, podendo ser complementada por medidas de contingência.

- **Evitar:** eliminar a ameaça, por exemplo, retirando uma mudança não essencial do escopo aprovado.
- **Mitigar:** reduzir a probabilidade de ocorrência e/ou o impacto.
- **Transferir:** atribuir contratualmente a terceiro parte das consequências ou responsabilidades; não elimina a responsabilidade do projeto pela entrega.
- **Aceitar:** reconhecer o risco e monitorá-lo, com ou sem reserva ou plano de contingência.

> **Restrição importante:** Não é viável simplesmente evitar o risco da integração eliminando-a, pois ela é crítica e obrigatória. A resposta deve preservar esse requisito.

## 2. Estratégia, justificativa e ações por risco

### R01. Falha na integração com o prontuário
- **Estratégia principal:** **Mitigar**.
- **Justificativa:** A instabilidade já foi observada e a integração é indispensável. É necessário reduzir a frequência das falhas e limitar seus efeitos, em vez de retirar a funcionalidade.
- **Ações associadas:**
  1. Priorizar uma prova de integração ponta a ponta com os fluxos críticos antes de avançar em funções secundárias.
  2. Criar testes de contrato e integração automatizados, com respostas válidas, erros e indisponibilidade.
  3. Implementar timeout, retentativas limitadas com backoff, circuit breaker quando aplicável e logs sem dados sensíveis.
  4. Estabelecer com o fornecedor canal de escalonamento e janela de resolução de incidentes.
  5. **Contingência:** bloquear operações que dependam de confirmação do prontuário e comunicar a indisponibilidade ao usuário, evitando confirmação falsa de agendamento.

### R02. Incompatibilidade por mudanças na API externa
- **Estratégia principal:** **Mitigar**.
- **Justificativa:** O projeto não controla as atualizações do sistema externo, mas pode detectar mudanças rapidamente e reduzir o retrabalho.
- **Ações associadas:**
  1. Formalizar contrato de interface: endpoints, autenticação, esquemas, códigos de erro e política de versionamento.
  2. Criar camada adaptadora para isolar mudanças da API do restante do aplicativo.
  3. Executar testes de contrato a cada nova versão informada e antes de cada liberação.
  4. Solicitar aviso prévio de alterações e ambiente de homologação compatível.

### R03. Atraso por documentação insuficiente da API
- **Estratégia principal:** **Mitigar**.
- **Justificativa:** A falta de especificação causa experimentação, ambiguidades e retrabalho; a equipe precisa converter dúvidas em evidências verificáveis.
- **Ações associadas:**
  1. Manter catálogo de operações, exemplos de requisição/resposta e erros efetivamente observados.
  2. Solicitar documentação OpenAPI ou equivalente e sessões técnicas com o fornecedor.
  3. Registrar dúvidas bloqueantes com responsável e prazo de retorno acordado.
  4. Criar mocks e testes baseados em contratos confirmados, sem tratar hipóteses como comportamento garantido.

### R04. Expansão não controlada do escopo
- **Estratégia principal:** **Evitar**.
- **Justificativa:** É possível evitar a incorporação automática de novas regras sem avaliação. Isso protege a capacidade limitada da equipe e a entrega do escopo essencial.
- **Ações associadas:**
  1. Estabelecer uma linha de base de requisitos e critérios de aceite para o fluxo de agendamento.
  2. Exigir análise de impacto em prazo, esforço, testes e integração antes de aprovar alterações.
  3. Submeter mudanças à decisão do patrocinador ou responsável pelo produto.
  4. Adiar solicitações não essenciais para versão posterior, mediante aprovação explícita.

### R05. Retrabalho em funcionalidades já implementadas
- **Estratégia principal:** **Mitigar**.
- **Justificativa:** Algumas alterações de negócio podem ser inevitáveis; reduzir acoplamento e detectar regressões diminui o esforço adicional.
- **Ações associadas:**
  1. Mapear dependências entre telas, regras de agendamento, serviços e integração.
  2. Centralizar regras de validação em componentes testáveis e versionados.
  3. Criar testes automatizados de regressão para fluxos já concluídos.
  4. Revisar estimativas e reservar capacidade para retrabalho aprovado.

### R06. Atraso no cronograma
- **Estratégia principal:** **Mitigar**.
- **Justificativa:** O atraso decorre de vários riscos combinados; é necessário reduzir o impacto sobre os marcos críticos e tornar o plano executável.
- **Ações associadas:**
  1. Reestimar tarefas restantes com participação dos quatro desenvolvedores e do tester.
  2. Identificar o caminho crítico, destacando integração, testes ponta a ponta e homologação.
  3. Priorizar funcionalidades indispensáveis e negociar prazo ou escopo não crítico com os stakeholders.
  4. Acompanhar semanalmente impedimentos, trabalho concluído e previsão de término; replanejar quando houver desvio relevante.

### R07. Sobrecarga e queda de produtividade da equipe
- **Estratégia principal:** **Mitigar**.
- **Justificativa:** A sobrecarga já foi relatada e pode elevar defeitos e atrasos. Aumentar horas de trabalho indiscriminadamente tende a agravar o problema.
- **Ações associadas:**
  1. Limitar trabalho em progresso e evitar tarefas simultâneas sem prioridade clara.
  2. Reservar capacidade explícita para suporte à integração e correção de defeitos.
  3. Redistribuir atividades e realizar revisão de código em pares nos componentes críticos.
  4. Escalar necessidade de reforço temporário ou renegociação de prazo se a capacidade permanecer insuficiente.

### R08. Gargalo de testes e qualidade
- **Estratégia principal:** **Mitigar**.
- **Justificativa:** Um único tester é ponto de concentração de trabalho. Automação e responsabilidade compartilhada pela qualidade reduzem o risco de filas e defeitos não detectados.
- **Ações associadas:**
  1. Desenvolvedores devem executar testes unitários e de integração antes de entregar funcionalidades ao tester.
  2. Automatizar prioritariamente regressões de cadastro, disponibilidade, agendamento e integração.
  3. Definir critérios de entrada e saída dos testes e triagem diária de defeitos críticos.
  4. Reservar tempo específico para testes exploratórios, concorrência de reservas e homologação ponta a ponta.

### R09. Defeitos no agendamento
- **Estratégia principal:** **Mitigar**.
- **Justificativa:** Erros no núcleo funcional prejudicam usuários e operação médica, mas podem ser reduzidos por validações consistentes e testes direcionados.
- **Ações associadas:**
  1. Validar regras no servidor, não apenas na interface móvel.
  2. Testar concorrência, duplicidade, cancelamentos, remarcações, fusos e horários indisponíveis.
  3. Garantir operações atômicas ou controles equivalentes para impedir reservas conflitantes.
  4. Homologar cenários de negócio com representantes das equipes médicas.

### R10. Inconsistência de dados entre sistemas
- **Estratégia principal:** **Mitigar**.
- **Justificativa:** Divergências podem comprometer a confiança nos registros e a operação. A instabilidade externa exige mecanismos de consistência e recuperação.
- **Ações associadas:**
  1. Definir qual sistema é fonte de verdade para cada dado e estado de agendamento.
  2. Utilizar identificadores de correlação, idempotência e tratamento explícito de falhas parciais.
  3. Implementar conciliação periódica e fila controlada de pendências, se compatível com a API.
  4. Alertar sobre divergências e prever procedimento de correção auditável.

### R11. Exposição de dados pessoais e de saúde
- **Estratégia principal:** **Mitigar**.
- **Justificativa:** O impacto potencial é crítico e não pode ser eliminado apenas por contrato. O projeto deve manter controles próprios de segurança e privacidade, observando a LGPD.
- **Ações associadas:**
  1. Aplicar menor privilégio, autenticação robusta e autorização por perfil e por recurso.
  2. Proteger dados em trânsito e em repouso, gerenciar segredos fora do código e restringir logs.
  3. Minimizar coleta e retenção de dados pessoais e de saúde conforme a finalidade do sistema.
  4. Realizar testes de segurança da API e do aplicativo, revisão de dependências e plano de resposta a incidentes.
  5. Formalizar responsabilidades de proteção de dados com o fornecedor; eventual **transferência contratual parcial** não substitui a mitigação interna.

### R12. Falha no envio de notificações
- **Estratégia principal:** **Aceitar**, com contingência monitorada.
- **Justificativa:** Comparado à integração obrigatória e à integridade dos agendamentos, o impacto foi classificado como médio. Com recursos escassos, pode-se tolerar falhas pontuais desde que o agendamento permaneça consultável e correto.
- **Ações associadas:**
  1. Monitorar taxas de falha e filas de notificações.
  2. Permitir ao usuário consultar no aplicativo o estado atualizado da consulta, independentemente da mensagem.
  3. Prever reenvio controlado e comunicação alternativa para falhas persistentes, conforme viabilidade.
  4. Reclassificar o risco se notificações forem definidas como requisito obrigatório de segurança ou aceite.

### R13. Dependência excessiva do fornecedor externo
- **Estratégia principal:** **Transferir parcialmente**.
- **Justificativa:** O fornecedor controla a API e sua disponibilidade. Compromissos contratuais podem alocar responsabilidades por suporte e mudanças, mas o risco de não entregar o aplicativo permanece com o projeto.
- **Ações associadas:**
  1. Negociar SLA de disponibilidade, atendimento e resposta a incidentes, com critérios mensuráveis.
  2. Definir aviso prévio de mudanças incompatíveis, versionamento e acesso a ambiente de homologação.
  3. Prever responsabilidades por falhas e mecanismos de escalonamento no contrato, quando juridicamente viáveis.
  4. Manter plano interno de contingência e acompanhamento do fornecedor, pois a transferência é apenas parcial.

### R14. Homologação ou entrega inviabilizada
- **Estratégia principal:** **Mitigar**.
- **Justificativa:** Como a integração é obrigatória, não é aceitável removê-la para declarar o projeto concluído. A viabilidade deve ser demonstrada antes da fase final.
- **Ações associadas:**
  1. Definir critérios de aceite verificáveis para os fluxos integrados, incluindo erros e recuperação.
  2. Antecipar uma homologação técnica incremental com participação do fornecedor e dos stakeholders.
  3. Estabelecer marco decisório de prontidão da integração antes da homologação final.
  4. Se o marco não for atingido, apresentar formalmente opções de replanejamento e seus impactos, sem considerar concluída a entrega obrigatória.

## 3. Sequência recomendada de execução

| Momento | Foco | Riscos relacionados | Entregável verificável |
|---|---|---|---|
| Imediato | Desbloquear integração e estabilizar requisitos | R01, R02, R03, R04, R13 | Contrato de API validado, lista de bloqueios e linha de base do escopo |
| Próximo ciclo de desenvolvimento | Reduzir retrabalho e recuperar previsibilidade | R05, R06, R07, R08 | Cronograma reestimado, capacidade priorizada e suíte mínima de regressão |
| Antes da homologação | Garantir integridade, segurança e critérios de aceite | R09, R10, R11, R14 | Evidências de testes ponta a ponta, conciliação e segurança |
| Contínuo | Monitorar comunicação e riscos residuais | R12 e demais riscos | Registro atualizado de incidentes, indicadores e decisões |

## 4. Acompanhamento e riscos residuais

O gerente do projeto deve manter, para cada risco, **responsável, prazo, status, evidência da ação e risco residual**. Recomenda-se revisar os riscos de integração e entrega a cada reunião de acompanhamento técnico, e a lista completa semanalmente.

Indicadores úteis: falhas nos testes de contrato da API, incidentes de integração em aberto, mudanças de requisito aprovadas, tarefas bloqueadas, defeitos críticos pendentes, tempo de fila de testes e resultados dos cenários ponta a ponta. Os limites de alerta devem ser pactuados com a equipe e os stakeholders, pois o cenário não informa histórico quantitativo suficiente para fixá-los.

**Nota:** As estratégias propostas são decisões gerenciais iniciais, condicionadas à validação com patrocinador, equipe técnica, área de segurança e fornecedor. Em particular, a aceitação de R12 deve ser revista se notificações se tornarem condição obrigatória de entrega.