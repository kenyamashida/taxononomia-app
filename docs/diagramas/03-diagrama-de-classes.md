# Diagrama de classes do domínio

Este é um diagrama conceitual de classes, não um mapa obrigatório de classes TypeScript ou modelos Prisma. As associações mostram responsabilidades e relações; repositories e adaptadores ficam fora do núcleo do domínio.

```mermaid
classDiagram
    class User {
        +UUID id
        +String displayName
        +AccountStatus status
        +submitProposal()
        +castVote()
    }
    class ResearcherProfile {
        +UUID userId
        +String orcidId
        +Boolean publicProfile
    }
    class ExpertiseClaim {
        +UUID id
        +String taxonomicScope
        +VerificationStatus status
        +requestReassessment()
    }
    class VerificationSignal {
        +String kind
        +String source
        +DateTime assessedAt
        +String rationale
    }
    class TaxonConcept {
        +UUID id
        +URI stableUri
        +String lifecycleStatus
        +getCurrentOpinion()
    }
    class NameUsage {
        +UUID id
        +String scientificNameVerbatim
        +String authorship
        +Rank rank
        +String taxonomicStatus
    }
    class NomenclaturalAct {
        +UUID id
        +ActType type
        +String zooBankLsid
        +String codeReference
    }
    class NomenclaturalCode {
        +String codeKey
        +String version
        +URI sourceUri
    }
    class TaxonomicOpinion {
        +UUID id
        +String authorityScope
        +OpinionStatus status
        +DateTime adoptedAt
        +supersede()
    }
    class TaxonRelation {
        +UUID id
        +RelationType type
        +DateTime validFrom
        +DateTime validTo
    }
    class Proposal {
        +UUID id
        +ProposalType type
        +ProposalState state
        +int currentRevision
        +submit()
        +requestChanges()
        +openVoting()
        +withdraw()
    }
    class ProposalRevision {
        +UUID id
        +int revisionNumber
        +String rationale
        +JSON proposedChange
    }
    class EvidenceItem {
        +UUID id
        +EvidenceType type
        +String claim
        +String limitations
    }
    class Citation {
        +UUID id
        +String doi
        +String title
        +int publicationYear
    }
    class ReviewComment {
        +UUID id
        +String body
        +DateTime createdAt
    }
    class VotingPolicyVersion {
        +UUID id
        +int version
        +JSON rules
        +isEligible()
        +calculateWeight()
    }
    class VotingRound {
        +UUID id
        +RoundState state
        +DateTime openedAt
        +DateTime closesAt
        +close()
        +calculateOutcome()
    }
    class Vote {
        +UUID id
        +VoteChoice choice
        +DateTime castAt
    }
    class VoteWeightSnapshot {
        +Decimal appliedWeight
        +String rationaleSnapshot
        +String expertiseSnapshot
    }
    class ConflictDeclaration {
        +UUID id
        +String disclosure
        +ConflictResolution resolution
        +DateTime resolvedAt
    }
    class Dataset {
        +UUID id
        +String sourceSystem
        +String sourceDatasetKey
        +String licenseUri
    }
    class OccurrenceRecord {
        +UUID id
        +String sourceRecordKey
        +String scientificNameVerbatim
        +CoordinateAccess accessLevel
    }
    class ConceptMapping {
        +MappingRelation relation
        +Decimal confidence
        +String methodVersion
    }
    class ImportRun {
        +UUID id
        +String state
        +String connectorVersion
        +start()
        +recordFailure()
        +complete()
    }
    class QualityAssessment {
        +UUID id
        +String result
        +String ruleVersion
    }
    class ExternalIdentifier {
        +String namespace
        +String value
        +URI sourceUri
    }
    class SensitiveDataPolicy {
        +String policyLevel
        +String publicGeneralization
        +DateTime reviewedAt
    }

    User "1" --> "0..1" ResearcherProfile : profile
    User "1" --> "0..*" ExpertiseClaim : claims
    ExpertiseClaim "1" --> "1..*" VerificationSignal : assessed by
    ExpertiseClaim "0..*" --> "0..1" TaxonConcept : scope

    Dataset "1" --> "0..*" NameUsage : publishes
    NameUsage "0..*" --> "0..1" NomenclaturalCode : governed by
    NomenclaturalAct "0..*" --> "1" NameUsage : involves
    NomenclaturalCode "1" --> "0..*" NomenclaturalAct : constrains
    TaxonomicOpinion "1" *-- "1..*" TaxonRelation : asserts
    TaxonRelation "0..*" --> "1" TaxonConcept : subject
    TaxonRelation "0..*" --> "1" TaxonConcept : object
    ConceptMapping "0..*" --> "1" NameUsage : source usage
    ConceptMapping "0..*" --> "1" TaxonConcept : mapped concept
    NomenclaturalAct "0..*" --> "1" Citation : documented by

    User "1" --> "0..*" Proposal : authors
    Proposal "1" *-- "1..*" ProposalRevision : versions
    ProposalRevision "1" --> "0..*" EvidenceItem : cites
    EvidenceItem "0..*" --> "0..1" Citation : bibliographic source
    ProposalRevision "1" --> "0..*" ReviewComment : discussion
    User "1" --> "0..*" ReviewComment : writes
    ReviewComment "0..1" --> "0..*" ReviewComment : parent/replies
    Proposal "1" --> "0..*" ConflictDeclaration : declares
    User "1" --> "0..*" ConflictDeclaration : participant
    User "0..1" --> "0..*" ConflictDeclaration : resolves

    Proposal "1" *-- "0..*" VotingRound : rounds
    VotingRound "1" --> "1" VotingPolicyVersion : frozen policy
    VotingRound "1" *-- "0..*" Vote : receives
    User "1" --> "0..*" Vote : casts
    Vote "1" *-- "1" VoteWeightSnapshot : freezes weight
    Proposal "0..1" --> "0..1" TaxonomicOpinion : accepted outcome

    Dataset "1" *-- "0..*" OccurrenceRecord : provides
    ImportRun "0..*" --> "1" Dataset : imports
    OccurrenceRecord "0..*" --> "0..1" NameUsage : identified as
    EvidenceItem "0..*" --> "0..1" OccurrenceRecord : occurrence evidence
    OccurrenceRecord "1" --> "0..*" QualityAssessment : assessed by
    TaxonConcept "0..1" --> "0..*" SensitiveDataPolicy : protected by
    Dataset "0..1" --> "0..*" SensitiveDataPolicy : restricts
    ExternalIdentifier "0..*" --> "1" TaxonConcept : identifies
```

## Invariantes de domínio representados

- Um `NameUsage` existe no contexto de uma fonte/checklist; não é sinônimo de `TaxonConcept`.
- Uma `TaxonomicOpinion` agrupa relações adotadas e tem validade/histórico; opiniões anteriores permanecem consultáveis.
- Uma proposta pode ter revisões e rodadas de votação. A política da rodada não muda depois que a votação começa.
- Votos e seus pesos precisam ser preservados como snapshot, mesmo após atualização de expertise.
- `EvidenceItem` pode ser um artigo, ocorrência ou outra fonte permitida; a força e as limitações da evidência são distintas da decisão.
- O vínculo de ORCID autentica um identificador com consentimento, não atesta especialidade.
- Importadores criam/atualizam dados da fonte, nunca aplicam `TaxonomicOpinion`.

## Serviços de domínio sugeridos

- `ProposalWorkflow`: valida transições e revisões.
- `EligibilityPolicy`: determina elegibilidade, conflito/recusa e peso com regra versionada.
- `VotingService`: abre/fecha rodadas e calcula resultado/quórum sem depender da UI.
- `OpinionPublisher`: transforma resultado final aceito em opinião versionada numa transação.
- `NameMatchingService`: retorna correspondências explicáveis; não decide validade taxonômica.
- `SensitiveDataPolicyService`: aplica geoprivacidade nas leituras e exports.
- `ImportOrchestrator`: controla conectores e jobs idempotentes, isolado do modelo de decisão.
