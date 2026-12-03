# Arquitetura técnica

## Princípios

- **Monólito modular primeiro:** deploy e transações simples no MVP; separar workers do processo web por carga, mas não introduzir microserviços antes de necessidade comprovada.
- **Domínio protegido de fornecedores:** fontes externas e provedores de autenticação são adaptadores, não modelos centrais.
- **PostgreSQL como fonte transacional:** integridade referencial, histórico, consultas relacionais e flexibilidade para índices geoespaciais futuros.
- **Escritas explícitas e auditáveis:** comandos de domínio; evitar atualizações genéricas que contornem invariantes.
- **Falhar com transparência:** erros de importação e cálculos incompletos não se parecem com sucesso; manter estado de job e erros acionáveis.
- **Reprodutibilidade:** versão de regra, algoritmo, fonte e parâmetros ficam associados ao resultado.
- **Interoperabilidade por adaptadores:** serializações e endpoints mapeiam o modelo de domínio para padrões TDWG sem fazer de um provedor externo a fonte de verdade.

## Stack proposta

| Camada | Proposta | Observações |
|---|---|---|
| Web/API | Next.js + TypeScript | Monólito modular; endpoints tipados, renderização server-side para páginas públicas. |
| Persistência | PostgreSQL + Prisma | Migrations versionadas e constraints no banco para invariantes críticas. |
| Identidade | Auth.js + OAuth/OIDC | MFA/contas privilegiadas quando suportado; email não torna alguém especialista. |
| Jobs | Worker TypeScript separado, fila persistida em PostgreSQL no MVP | Importações longas assíncronas, retry limitado, backoff e idempotência. |
| Referências | DOI/Crossref adapter opcional | Metadados são sugestão; usuário confirma a referência. |
| Infra | Aplicação e banco gerenciados, ambientes dev/staging/prod | Escolher fornecedor após requisitos de orçamento, região, backup e residência de dados. |
| Geoespacial | PostGIS opcional | Decidir após confirmar consultas de mapa; coordenadas podem permanecer lat/lon no MVP. |

## Contexto e módulos

Diagramas completos de contexto, componentes e implantação: [docs/diagramas](../diagramas/00-indice.md).

```text
Navegador
   |
Web/API (Next.js)
   |-- Identidade e perfil de especialista
   |-- Catálogo taxonômico e busca
   |-- Propostas, revisão e votação
   |-- Citações/evidências
   |-- Administração e auditoria
   |
PostgreSQL <---- Worker de ingestão
                     |-- GBIF Taxon/ChecklistBank
                     |-- GBIF Occurrence/Download
                     |-- SiBBr dataset adapter
                     |-- Crossref opcional
```

Separar módulos por domínio dentro de um único deployment/repositório. O worker consome jobs versionados e compartilha validações/use cases com a aplicação; integrações externas não escrevem diretamente nas tabelas de decisão.

## Modelo conceitual

- `User`, `ResearcherProfile`, `ExpertiseClaim`, `VerificationSignal`: conta, perfil, área e sinais avaliados. Evidência de identidade não precisa ser pública.
- `TaxonConcept`, `TaxonRelation`: conceitos estáveis e relações taxonômicas versionadas (parent-child, divisão, fusão).
- `NameUsage`, `NomenclaturalAct`, `NomenclaturalCode`: nome conforme fonte/ato e código aplicável; manter autoria, data, tipo e referência quando fornecidos.
- `TaxonomicOpinion`: classificação adotada por comunidade/autoridade, escopo, validade temporal, autor e proveniência.
- `Proposal`, `ProposalRevision`, `ReviewComment`, `ProposalEvidence`: mudança proposta, snapshots/diffs, discussão e evidências.
- `VotingPolicyVersion`, `VotingRound`, `Vote`, `VoteWeightSnapshot`: política, rodada, voto e peso congelado.
- `Citation`, `Dataset`, `OccurrenceRecord`: referência, conjunto e observação.
- `ImportRun`, `ImportRecordError`, `AuditEvent`: execução, erros por registro e trilha de eventos.
- `ExternalIdentifier`, `ConceptMapping`, `QualityAssessment`, `SensitiveDataPolicy`: identificadores externos, relações entre conceitos, avaliação explicável de qualidade e decisão de exposição geográfica.

### Estratégia de persistência

- Chaves internas UUID; chaves externas preservadas como strings com namespace/source.
- Relação hierárquica como adjacency list (`parentConceptId`) com consulta recursiva/indexada; relações complexas e opinião histórica em tabela própria.
- Um `TaxonConcept` não é a string do nome; um nome pode ter vários usos e relações de sinonímia por fonte.
- Evitar deletes físicos de registros de domínio publicados; usar estado, tombstone e eventos de supersessão.
- Versionar opiniões taxonômicas e identificá-las com URLs estáveis; disponibilizar snapshot versionado/exportável. DOI para releases de dados pode ser adicionado quando o fluxo de publicação e citação justificar.
- Constraints únicas para (`source`, `datasetKey`, `sourceRecordId`) e voto ativo por (`roundId`, `userId`).
- Transações ao fechar votação e criar opinião nova; controle otimista de versão em propostas concorrentes.
- Considerar particionar ocorrências ou usar PostGIS apenas após volume/consulta medidos.

## Interfaces de aplicação

APIs versionadas ou contratos tipados equivalentes para:

- busca, detalhe de conceito, usos por checklist/fonte e ocorrências paginadas;
- criar/editar revisão de proposta, anexar evidência, comentar e solicitar revisão;
- avançar estados por comandos explícitos;
- criar/alterar voto apenas durante período aberto e dentro de elegibilidade;
- abrir importação, consultar estado/erros e reexecutar registros idempotentes;
- consultar eventos e resultado sem permitir alteração de auditoria pelo usuário.
- exportar conceitos/opiniões e registros de ocorrência em formatos interoperáveis, aplicando licenças, atribuição e políticas de sensibilidade.

Todos endpoints de escrita validam autorização no servidor; a UI não é fronteira de segurança.

## Decisões de arquitetura (ADRs iniciais)

### ADR-001: monólito modular

**Decisão:** Next.js/TypeScript com worker independente no mesmo código-base.

**Motivo:** reduz operação e permite lógica de domínio compartilhada enquanto o tráfego e as equipes são pequenos.

**Revisitar se:** ingestion precisar de escala isolada, deploy independente ou ownership de equipe.

### ADR-002: PostgreSQL relacional

**Decisão:** usar PostgreSQL, sem grafo/NoSQL no MVP.

**Motivo:** transações, restrições, histórico e relações taxonômicas são centrais; consultas recursivas atendem hierarquia inicial.

**Revisitar se:** medições de consultas de grafo indicarem gargalo persistente.

### ADR-003: afirmação de fonte não é consenso

**Decisão:** preservar taxon usages e ocorrências de fontes separadamente de opiniões locais.

**Motivo:** checklists divergem e a atualização de fonte não pode sobrescrever decisões comunitárias.

### ADR-004: não automatizar interpretação completa do ICZN

**Decisão:** validar formato/requisitos estruturais onde seguro e oferecer referências, mas encaminhar interpretações complexas a especialistas.

**Motivo:** disponibilidade, prioridade, tipos e exceções podem depender do contexto e de decisões formais.

### ADR-005: padrões de intercâmbio, modelo interno protegido

**Decisão:** adotar mapeamentos documentados para Darwin Core em ocorrências e TCS em taxon names, taxon concepts, nomenclatural types e concept mappings.

**Motivo:** padrões complementares reduzem ambiguidade e facilitam importação/exportação sem forçar a persistência interna a copiar cada detalhe de um esquema externo.

**Revisitar se:** o escopo do MVP não precisar de exportação taxonômica; ainda assim, manter IDs e proveniência desde o início.

### ADR-006: integração com registros e identificadores externos

**Decisão:** autenticar/armazenar ORCID quando o usuário optar por vincular sua conta; ligar ZooBank e identificadores externos quando disponíveis. Não tratar esses IDs como prova automática de competência ou de validade taxonômica.

**Motivo:** desambiguação e resolução de referências são úteis, mas identidade, qualificação científica e decisão nomenclatural são conceitos diferentes.

### ADR-007: qualidade automatizada informa, não delibera

**Decisão:** validações, flags do GBIF e algoritmos de matching geram avaliações com regras/versões visíveis, sem atualizar opiniões comunitárias.

**Motivo:** flags e match confidence descrevem qualidade ou correspondência de registros, não a verdade final de uma hipótese taxonômica.
