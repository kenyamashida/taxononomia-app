# Diagramas e modelos do sistema

Este conjunto representa a arquitetura planejada do MVP, ainda não uma aplicação implementada. Os diagramas usam Mermaid para renderização no GitHub e devem evoluir junto com as decisões de domínio e os ADRs.

| Diagrama | Finalidade |
|---|---|
| [Contexto e componentes](01-contexto-arquitetura.md) | Limites do sistema, atores, módulos e integrações externas. |
| [Modelo relacional](02-modelo-relacional.md) | ERD, tabelas principais, chaves, constraints e regras de persistência planejadas para PostgreSQL. |
| [Classes do domínio](03-diagrama-de-classes.md) | Conceitos e relações centrais sem acoplamento ao ORM. |
| [Propostas e votação](04-fluxo-de-propostas.md) | Máquina de estados e sequência de revisão, decisão e recurso. |
| [Ingestão e implantação](05-ingestao-e-implantacao.md) | Sequência de ETL e topologia de execução/limites de confiança. |

## Convenções

- Diagramas são modelos de projeto, não migrations nem contratos finais de API.
- Setas indicam dependência ou fluxo; cardinalidades aparecem nos ERDs e classes.
- `TaxonConcept`, `NameUsage` e `TaxonomicOpinion` são objetos distintos. Uma correspondência de fonte nunca equivale automaticamente a uma opinião aceita.
- O ICZN governa nomenclatura zoológica no escopo inicial; decisões da plataforma não se apresentam como decisões da Comissão.
- Rever os modelos com especialistas antes de congelar schema ou política de votação.
