# Identificação de riscos do projeto

**Projeto:** Aplicativo móvel para agendamento de consultas médicas  
**Fase:** Desenvolvimento intermediário  
**Equipe:** 4 desenvolvedores e 1 tester  
**Premissa crítica:** A integração com o sistema externo de prontuário é indispensável à entrega.

Os riscos abaixo consideram os problemas já relatados e possíveis consequências para prazo, escopo, qualidade e segurança do aplicativo.

| ID | Risco identificado | Descrição breve | Contexto em que pode ocorrer |
|---|---|---|---|
| R01 | Falha na integração com o prontuário | A comunicação com o sistema externo pode falhar ou produzir dados inconsistentes, impedindo funcionalidades essenciais e a entrega do produto. | Durante o desenvolvimento, os testes integrados ou a operação, especialmente diante da instabilidade já observada. |
| R02 | Incompatibilidade por mudanças na API externa | Alterações em endpoints, autenticação, formatos de dados ou regras da API podem exigir retrabalho e interromper a integração. | Quando o fornecedor do prontuário atualizar o sistema sem aviso prévio ou sem preservar compatibilidade. |
| R03 | Atraso por documentação insuficiente da API | A ausência de especificações claras pode provocar interpretações incorretas, tentativas repetidas e demora na correção de falhas. | Na implementação e depuração das chamadas ao prontuário, sobretudo quando houver dependência de suporte do fornecedor. |
| R04 | Expansão não controlada do escopo | Novas validações e regras de negócio podem ampliar o trabalho sem revisão correspondente de prazo e capacidade. | Ao incorporar solicitações de stakeholders ao fluxo de agendamento após o início do desenvolvimento. |
| R05 | Retrabalho em funcionalidades já implementadas | Mudanças nos requisitos podem exigir alterações em telas, regras, serviços e testes existentes. | Quando novas regras de agendamento afetarem componentes concluídos ou em integração. |
| R06 | Atraso no cronograma | A soma de problemas de integração, mudanças de escopo e estimativas insuficientes pode comprometer marcos e a data de entrega. | Nos ciclos restantes de desenvolvimento, integração, homologação e correção de defeitos. |
| R07 | Sobrecarga e queda de produtividade da equipe | A concentração de tarefas em quatro desenvolvedores pode gerar fadiga, erros, gargalos e redução da velocidade de entrega. | Em períodos de retrabalho, correção urgente de integração e cumprimento simultâneo de prazos. |
| R08 | Gargalo de testes e qualidade | Um único tester pode não conseguir validar, no tempo disponível, todas as regras, regressões e cenários de integração. | Quando novas funcionalidades e correções chegarem simultaneamente à etapa de testes. |
| R09 | Defeitos no agendamento | Regras de validação incompletas ou conflitantes podem permitir horários indisponíveis, agendamentos duplicados ou bloqueios indevidos. | Na implementação ou alteração do fluxo de agendamento e na sincronização com a agenda médica. |
| R10 | Inconsistência de dados entre sistemas | Falhas de sincronização, respostas parciais ou tentativas repetidas podem produzir divergências entre agendamentos e registros externos. | Durante indisponibilidades, timeouts e retomadas de comunicação com o prontuário. |
| R11 | Exposição de dados pessoais e de saúde | Integrações e controles de acesso inadequados podem causar acesso não autorizado ou vazamento de informações sensíveis. | No cadastro, na autenticação, no tráfego de dados pela API e no armazenamento de informações do paciente; com possível impacto de conformidade com a LGPD. |
| R12 | Falha no envio de notificações | Mensagens de confirmação, alteração ou cancelamento podem não ser enviadas ou chegar com informações desatualizadas. | Quando houver alterações de agenda, falhas no serviço de notificações ou inconsistências no estado das consultas. |
| R13 | Dependência excessiva do fornecedor externo | A equipe pode ficar impossibilitada de resolver incidentes críticos sem acesso a documentação, ambiente de testes ou suporte tempestivo. | Durante bloqueios de integração ou mudanças unilaterais no sistema de prontuário. |
| R14 | Homologação ou entrega inviabilizada | Mesmo com as demais funcionalidades prontas, a integração crítica pode impedir a aprovação do sistema para uso. | Na homologação final, caso a API externa permaneça instável ou os fluxos integrados não atendam aos critérios de aceite. |

**Observação:** Os itens são riscos a monitorar, não afirmações de que todos os problemas já ocorreram. A instabilidade da integração, as mudanças de requisitos e a sobrecarga foram informadas como situações já observadas.