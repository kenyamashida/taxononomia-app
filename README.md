# taxononomia-app

Uma plataforma colaborativa para propor, revisar e documentar decisões taxonômicas, começando pela zoologia. Especialistas submetem propostas como em um fluxo de pull request; evidências científicas e regras nomenclaturais ficam vinculadas à decisão, e votos ponderados ajudam a determinar o consenso.

**Status:** planejamento. Este repositório registra a visão e o plano de engenharia; ainda não contém uma aplicação.

## Princípios do produto

- O ICZN é a referência normativa para nomenclatura zoológica no MVP. Votos comunitários expressam decisões taxonômicas e não substituem o Código nem decisões da Comissão.
- Artigo ou registro novo pode iniciar uma revisão; não remove um táxon automaticamente.
- Uma proposta e seu resultado devem ser reproduzíveis, atribuídos a fontes e preservados no histórico.
- Dados do GBIF e SiBBr mantêm origem, identificadores, licença e atribuição; ocorrências não são tratadas como parecer taxonômico.
- A arquitetura começa com zoologia, mas deve permitir outros grupos e os respectivos códigos no futuro.

## Plano de engenharia

- [Visão, escopo e roadmap](docs/plano/00-visao-e-roadmap.md)
- [Requisitos e domínio](docs/plano/01-requisitos-e-dominio.md)
- [Arquitetura técnica](docs/plano/02-arquitetura-tecnica.md)
- [Integração de dados GBIF e SiBBr](docs/plano/03-integracao-de-dados.md)
- [Qualidade, segurança e operação](docs/plano/04-qualidade-seguranca-operacao.md)
- [Riscos, decisões e referências](docs/plano/05-riscos-decisoes-referencias.md)
- [Interoperabilidade, governança e melhorias propostas](docs/plano/06-interoperabilidade-governanca.md)

## Diagramas e modelos

Os diagramas Mermaid são renderizados pelo GitHub. O modelo relacional documenta a proposta de schema PostgreSQL; não há banco implantado nem migrations neste repositório ainda.

- [Índice dos diagramas](docs/diagramas/00-indice.md)
- [Contexto e arquitetura de componentes](docs/diagramas/01-contexto-arquitetura.md)
- [Modelo relacional (ERD) e regras do schema](docs/diagramas/02-modelo-relacional.md)
- [Diagrama de classes do domínio](docs/diagramas/03-diagrama-de-classes.md)
- [Estados e sequência de revisão/votação](docs/diagramas/04-fluxo-de-propostas.md)
- [Sequência de ingestão e implantação](docs/diagramas/05-ingestao-e-implantacao.md)

## Decisões ainda abertas

Antes de uma beta pública, a comunidade piloto deverá definir a fórmula de ponderação e o quórum, a política de voto público/oculto, critérios para verificar especialistas, o recorte inicial de conjuntos e a licença deste projeto.
