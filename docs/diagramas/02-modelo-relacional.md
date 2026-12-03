# Modelo relacional proposto

Este ERD descreve um schema conceitual para PostgreSQL. Ele ainda não foi convertido em migrations e deve ser revisto com taxonomistas e engenheiros de dados antes da implementação.

## ERD — domínio, revisão e decisão

```mermaid
erDiagram
    USER {
        uuid id PK
        string email UK
        string display_name
        datetime created_at
        string account_status
    }
    RESEARCHER_PROFILE {
        uuid user_id PK, FK
        string orcid_id UK
        string public_bio
        boolean profile_public
    }
    EXPERTISE_CLAIM {
        uuid id PK
        uuid user_id FK
        uuid taxon_concept_id FK
        string scope_description
        string status
    }
    VERIFICATION_SIGNAL {
        uuid id PK
        uuid expertise_claim_id FK
        string signal_type
        string source_url
        string assessment
        datetime assessed_at
    }
    TAXON_CONCEPT {
        uuid id PK
        string stable_uri UK
        datetime created_at
        string lifecycle_status
    }
    DATASET {
        uuid id PK
        string source_system
        string source_dataset_key
        string title
        string license_uri
        string attribution_text
        string source_version
    }
    OCCURRENCE_RECORD {
        uuid id PK
        uuid dataset_id FK
        string source_record_key
        string scientific_name_verbatim
    }
    NAME_USAGE {
        uuid id PK
        uuid dataset_id FK
        uuid nomenclatural_code_id FK
        string source_usage_key
        string scientific_name_verbatim
        string authorship
        string rank
        string taxonomic_status
        datetime source_updated_at
    }
    NOMENCLATURAL_CODE {
        uuid id PK
        string code_key UK
        string name
        string version
        string source_uri
    }
    CITATION {
        uuid id PK
        string doi UK
        string title
        string authors
        int publication_year
        string source_uri
    }
    NOMENCLATURAL_ACT {
        uuid id PK
        uuid name_usage_id FK
        uuid code_id FK
        uuid citation_id FK
        string act_type
        string zoobank_lsid
        string source_uri
    }
    TAXONOMIC_OPINION {
        uuid id PK
        uuid proposal_id FK
        uuid supersedes_opinion_id FK
        uuid decided_by_user_id FK
        string authority_scope
        string decision_status
        datetime adopted_at
        datetime valid_until
    }
    TAXON_RELATION {
        uuid id PK
        uuid opinion_id FK
        uuid subject_concept_id FK
        uuid object_concept_id FK
        string relation_type
        uuid name_usage_id FK
    }
    PROPOSAL {
        uuid id PK
        uuid author_user_id FK
        uuid target_concept_id FK
        string proposal_type
        string current_state
        int current_revision
        datetime created_at
    }
    PROPOSAL_REVISION {
        uuid id PK
        uuid proposal_id FK
        int revision_number
        string rationale
        string proposed_change_json
        datetime created_at
    }
    EVIDENCE_ITEM {
        uuid id PK
        uuid citation_id FK
        uuid occurrence_id FK
        string claim_text
        string evidence_type
    }
    PROPOSAL_EVIDENCE {
        uuid proposal_revision_id PK, FK
        uuid evidence_item_id PK, FK
        string relevance_note
    }
    REVIEW_COMMENT {
        uuid id PK
        uuid proposal_revision_id FK
        uuid user_id FK
        uuid parent_comment_id FK
        string body
        datetime created_at
    }
    VOTING_POLICY_VERSION {
        uuid id PK
        string policy_key
        int version
        string rules_json
        datetime effective_at
    }
    VOTING_ROUND {
        uuid id PK
        uuid proposal_id FK
        uuid policy_version_id FK
        string round_state
        datetime opened_at
        datetime closed_at
    }
    VOTE {
        uuid id PK
        uuid round_id FK
        uuid user_id FK
        string choice
        datetime cast_at
    }
    VOTE_WEIGHT_SNAPSHOT {
        uuid vote_id PK, FK
        decimal applied_weight
        string rationale_snapshot
        string expertise_snapshot_json
    }
    CONFLICT_DECLARATION {
        uuid id PK
        uuid proposal_id FK
        uuid user_id FK
        uuid resolved_by_user_id FK
        string declaration
        string resolution
        datetime resolved_at
    }

    USER ||--o| RESEARCHER_PROFILE : has
    USER ||--o{ EXPERTISE_CLAIM : submits
    TAXON_CONCEPT ||--o{ EXPERTISE_CLAIM : scopes
    EXPERTISE_CLAIM ||--o{ VERIFICATION_SIGNAL : evaluated_by

    DATASET ||--o{ NAME_USAGE : publishes
    NOMENCLATURAL_CODE o|--o{ NAME_USAGE : governs
    NAME_USAGE ||--o{ NOMENCLATURAL_ACT : involved_in
    NOMENCLATURAL_CODE ||--o{ NOMENCLATURAL_ACT : constrains
    CITATION ||--o{ NOMENCLATURAL_ACT : documents

    USER ||--o{ PROPOSAL : authors
    TAXON_CONCEPT o|--o{ PROPOSAL : target
    PROPOSAL ||--|{ PROPOSAL_REVISION : versions
    PROPOSAL_REVISION ||--o{ PROPOSAL_EVIDENCE : cites
    EVIDENCE_ITEM ||--o{ PROPOSAL_EVIDENCE : supports
    CITATION o|--o{ EVIDENCE_ITEM : bibliographic_source
    OCCURRENCE_RECORD o|--o{ EVIDENCE_ITEM : occurrence_source
    REVIEW_COMMENT }o--|| PROPOSAL_REVISION : discusses
    USER ||--o{ REVIEW_COMMENT : writes

    PROPOSAL ||--o{ VOTING_ROUND : has
    VOTING_POLICY_VERSION ||--o{ VOTING_ROUND : governs
    VOTING_ROUND ||--o{ VOTE : receives
    USER ||--o{ VOTE : casts
    VOTE ||--|| VOTE_WEIGHT_SNAPSHOT : freezes_weight
    PROPOSAL ||--o{ CONFLICT_DECLARATION : records
    USER ||--o{ CONFLICT_DECLARATION : declares

    PROPOSAL o|--o| TAXONOMIC_OPINION : may_result_in
    TAXONOMIC_OPINION ||--o{ TAXON_RELATION : asserts
    TAXON_CONCEPT ||--o{ TAXON_RELATION : subject
    TAXON_CONCEPT ||--o{ TAXON_RELATION : object
    NAME_USAGE o|--o{ TAXON_RELATION : names
    TAXONOMIC_OPINION o|--o{ TAXONOMIC_OPINION : supersedes
```

## ERD — ingestão, ocorrências e controles

```mermaid
erDiagram
    DATASET {
        uuid id PK
        string source_system
        string source_dataset_key
        string license_uri
        string source_version
    }
    IMPORT_RUN {
        uuid id PK
        uuid dataset_id FK
        string connector_version
        string state
        string query_parameters_json
        datetime started_at
        datetime completed_at
    }
    IMPORT_RECORD_ERROR {
        uuid id PK
        uuid import_run_id FK
        string source_record_key
        string error_code
        string details
    }
    OCCURRENCE_RECORD {
        uuid id PK
        uuid dataset_id FK
        uuid name_usage_id FK
        string source_record_key
        string occurrence_id
        string scientific_name_verbatim
        decimal latitude
        decimal longitude
        string coordinate_access_level
    }
    NAME_USAGE {
        uuid id PK
        uuid dataset_id FK
        string source_usage_key
        string scientific_name_verbatim
    }
    TAXON_CONCEPT {
        uuid id PK
        string stable_uri UK
    }
    EVIDENCE_ITEM {
        uuid id PK
        uuid occurrence_id FK
        string evidence_type
        string claim_text
    }
    QUALITY_ASSESSMENT {
        uuid id PK
        uuid occurrence_id FK
        uuid name_usage_id FK
        string assessment_type
        string result
        string rule_version
        datetime assessed_at
    }
    CONCEPT_MAPPING {
        uuid id PK
        uuid taxon_concept_id FK
        uuid name_usage_id FK
        string mapping_relation
        decimal confidence
        string method_version
    }
    EXTERNAL_TAXON_IDENTIFIER {
        uuid id PK
        uuid taxon_concept_id FK
        string namespace
        string external_id
        string source_uri
    }
    SENSITIVE_DATA_POLICY {
        uuid id PK
        uuid taxon_concept_id FK
        uuid dataset_id FK
        string policy_level
        string public_generalization
        datetime reviewed_at
    }
    DATASET ||--o{ IMPORT_RUN : ingested_by
    IMPORT_RUN ||--o{ IMPORT_RECORD_ERROR : reports
    DATASET ||--o{ OCCURRENCE_RECORD : provides
    DATASET ||--o{ NAME_USAGE : publishes
    NAME_USAGE o|--o{ OCCURRENCE_RECORD : identified_as
    OCCURRENCE_RECORD o|--o{ EVIDENCE_ITEM : occurrence_source
    OCCURRENCE_RECORD o|--o{ QUALITY_ASSESSMENT : assessed
    NAME_USAGE o|--o{ QUALITY_ASSESSMENT : assessed
    TAXON_CONCEPT ||--o{ CONCEPT_MAPPING : target
    NAME_USAGE ||--o{ CONCEPT_MAPPING : source_usage
    TAXON_CONCEPT ||--o{ EXTERNAL_TAXON_IDENTIFIER : identified_by
    TAXON_CONCEPT o|--o{ SENSITIVE_DATA_POLICY : protects
    DATASET o|--o{ SENSITIVE_DATA_POLICY : constrains
```

## Dicionário resumido de entidades

| Grupo | Entidades | Propósito |
|---|---|---|
| Identidade e expertise | `User`, `ResearcherProfile`, `ExpertiseClaim`, `VerificationSignal` | Conta, ORCID opcional, alegações de área e sinais auditáveis; autenticação não equivale a competência. |
| Referência taxonômica | `TaxonConcept`, `NameUsage`, `NomenclaturalCode`, `NomenclaturalAct`, `TaxonRelation`, `TaxonomicOpinion` | Separa conceito, nome conforme fonte, ato regido pelo código e opinião/classificação adotada. |
| Colaboração | `Proposal`, `ProposalRevision`, `EvidenceItem`, `ProposalEvidence`, `ReviewComment` | Mudanças versionadas, justificativa, evidências citadas e discussão. |
| Governança | `VotingPolicyVersion`, `VotingRound`, `Vote`, `VoteWeightSnapshot`, `ConflictDeclaration` | Regras reproduzíveis, votação e peso congelados, conflito e resolução. |
| Dados externos | `Dataset`, `OccurrenceRecord`, `ImportRun`, `ImportRecordError`, `QualityAssessment`, `ConceptMapping`, `ExternalTaxonIdentifier`, `SensitiveDataPolicy` | Proveniência, importação idempotente, qualidade, correspondência e geoprivacidade. |

## Constraints e índices que o schema deverá impor

- `DATASET`: chave única (`source_system`, `source_dataset_key`); registrar versão da checklist/dataset sem substituí-la silenciosamente.
- `NAME_USAGE`: chave única por fonte e ID estável do uso, quando a fonte fornecer esse ID. Preservar `scientific_name_verbatim`.
- `OCCURRENCE_RECORD`: chave única (`dataset_id`, `source_record_key`); evitar deduplicação global apenas por nome, coordenada e data.
- `VOTING_POLICY_VERSION`: chave única (`policy_key`, `version`); versões publicadas são imutáveis.
- `VOTING_ROUND`: uma rodada ativa por proposta, salvo regra explícita para rodadas paralelas.
- `VOTE`: chave única (`round_id`, `user_id`); voto editável só enquanto a rodada permite e alterações geram eventos de auditoria.
- `VOTE_WEIGHT_SNAPSHOT`: um snapshot por voto; armazenar o peso e os sinais/versões usados no cálculo, sem recalcular votos históricos com o perfil atual.
- `PROPOSAL_REVISION`: chave única (`proposal_id`, `revision_number`); revisão publicada é imutável, correções criam nova revisão.
- `TAXON_RELATION`: impedir auto-relação para os tipos em que seja inválida; relações hierárquicas e semânticas devem ser validadas por tipo.
- `EVIDENCE_ITEM`: restrição `CHECK` garante exatamente uma fonte primária (por exemplo, uma `CITATION` ou `OCCURRENCE_RECORD`); para evidência composta, criar itens separados ligados à mesma revisão.
- `QUALITY_ASSESSMENT`: exatamente um alvo por registro (ocorrência ou uso de nome); regras e códigos são versionados.
- `SENSITIVE_DATA_POLICY`: regra pública mais restritiva prevalece; política pode ser atribuída por táxon e/ou dataset.
- `CONFLICT_DECLARATION`: chave única (`proposal_id`, `user_id`) para declaração vigente; mudanças de status/resolução mantêm trilha de auditoria.

## Regras de integridade e retenção

- Preferir UUIDs internos; nomes, ranks e chaves de terceiros não são chaves primárias do domínio.
- Usar FK e `ON DELETE RESTRICT` para decisões, votos, evidências publicadas e fontes citadas. Evitar apagar fatos que sustentam uma decisão.
- Informações transitórias de staging podem ter TTL e política de limpeza independente do ledger de decisão.
- Fechamento de votação e publicação da opinião resultante devem ocorrer numa única transação, com verificação de estado e quórum.
- Relações taxonômicas ligadas à `TaxonomicOpinion` dão validade temporal e proveniência; não atualizar `parent_id` como único histórico da classificação.
- Identificadores de integração com múltiplos alvos não devem usar `entity_type + entity_id` sem FK. Preferir tabelas de associação específicas ou FK opcionais com `CHECK` exigindo exatamente um alvo.
- Coordenadas devem ter controle de acesso e generalização em consultas/exports; não basta ocultá-las no frontend.

## Relação com o modelo de classes

O [diagrama de classes](03-diagrama-de-classes.md) mostra abstrações de domínio e operações. Este ERD é mais concreto sobre chaves, cardinalidades e constraints. Não se espera correspondência 1:1 entre classes de domínio e tabelas de persistência.
