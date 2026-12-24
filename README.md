# Análise de Riscos de Projeto: Aplicativo de Agendamento de Consultas Médicas

## Descrição do projeto

Este repositório apresenta um exercício de análise e gerenciamento de riscos de um projeto de desenvolvimento de aplicativo móvel para agendamento de consultas médicas. O sistema prevê cadastro de usuários, gestão da agenda médica, agendamento de consultas, envio de notificações e integração com um sistema externo de prontuário eletrônico.

O cenário analisado corresponde à fase intermediária de desenvolvimento, com funcionalidades já implementadas e outras em andamento. A equipe é formada por **4 desenvolvedores e 1 tester**. Entre os principais desafios estão a instabilidade da integração com o prontuário, a documentação insuficiente e as mudanças na API externa, as solicitações de alteração nas regras de agendamento e a sobrecarga da equipe. A integração com o prontuário é considerada **crítica para a entrega**.

## Objetivo do exercício

Aplicar práticas de gerenciamento de riscos e comunicação com stakeholders a um cenário de projeto de software, contemplando:

1. **Identificação de riscos:** levantar e descrever as ameaças ao projeto e os contextos em que podem ocorrer.
2. **Análise qualitativa:** avaliar probabilidade, impacto, prioridade e fatores condicionantes dos riscos identificados.
3. **Planejamento de respostas:** propor estratégias de evitar, mitigar, transferir ou aceitar riscos, com justificativas e ações associadas.
4. **Comunicação do status:** apresentar aos stakeholders o contexto, os principais riscos, as ações propostas, as decisões necessárias e os próximos passos em linguagem acessível.

O objetivo é apoiar a priorização de ações e a tomada de decisão, considerando as restrições de equipe e a dependência do sistema externo.

## Organização do repositório

```text
.
├── README.md
├── riscos/
│   ├── identificacao.md
│   ├── analise.md
│   └── respostas.md
└── comunicacao/
    └── status-stakeholders.md
```

| Arquivo | Conteúdo |
|---|---|
| [`README.md`](README.md) | Apresentação do projeto, objetivo do exercício e estrutura do repositório. |
| [`riscos/identificacao.md`](riscos/identificacao.md) | Lista dos riscos, descrições e contextos de ocorrência. |
| [`riscos/analise.md`](riscos/analise.md) | Análise qualitativa dos riscos, impactos, fatores condicionantes e prioridades. |
| [`riscos/respostas.md`](riscos/respostas.md) | Estratégias de resposta, justificativas, ações e orientações de acompanhamento. |
| [`comunicacao/status-stakeholders.md`](comunicacao/status-stakeholders.md) | Comunicação executiva da situação do projeto, com foco nas decisões dos stakeholders. |

**Ordem sugerida de leitura:** identificação → análise → respostas → comunicação aos stakeholders.

> **Nota:** O material constitui um exercício baseado no cenário descrito. As classificações de riscos e as ações propostas não representam medições reais nem comprovação de execução.