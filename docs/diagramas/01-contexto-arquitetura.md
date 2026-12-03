# Contexto e arquitetura de componentes

## Contexto do sistema

```mermaid
flowchart LR
    Visitor[Visitante]
    Contributor[Contribuidor]
    Expert[Especialista]
    Curator[Curador]

    subgraph Platform["Taxononomia App"]
        Web["Web pública e portal de propostas"]
        API["API de leitura e comandos"]
        Domain["Domínio: catálogo, propostas, votação"]
        DB[("PostgreSQL")]
        Worker["Worker de importação"]
    end

    GBIF["GBIF: Taxon e Occurrence"]
    SiBBr["SiBBr: conjuntos e exports"]
    ZooBank["ZooBank: atos/publicações zoológicas"]
    ORCID["ORCID: identidade autenticada opcional"]
    Crossref["Crossref: metadados DOI opcionais"]

    Visitor --> Web
    Contributor --> Web
    Expert --> Web
    Curator --> Web
    Web --> API
    API --> Domain
    Domain --> DB
    Worker --> DB
    Worker --> GBIF
    Worker --> SiBBr
    API -. referência externa .-> ZooBank
    API -. OAuth consentido .-> ORCID
    API -. enriquecimento bibliográfico .-> Crossref
```

**Limite de autoridade:** GBIF, SiBBr, ZooBank, ORCID e Crossref fornecem dados ou identificadores de origem. Nenhuma integração externa pode fechar uma proposta nem mudar, por conta própria, a opinião taxonômica vigente.

## Componentes e responsabilidades

```mermaid
flowchart TB
    Browser["Navegador"]
    subgraph App["Aplicação modular (Next.js / TypeScript)"]
        Catalog["Catálogo e busca"]
        Proposal["Propostas e revisões"]
        Voting["Política, elegibilidade e votação"]
        Identity["Conta, perfil e especialidade"]
        Evidence["Citações e evidências"]
        Admin["Curadoria, auditoria e governança"]
        ReadAPI["API pública versionada"]
    end
    subgraph Data["Persistência e processamento"]
        PG[("PostgreSQL")]
        Queue["Fila/jobs persistidos"]
        Ingest["Worker e conectores"]
        Staging["Staging temporário / manifesto"]
    end
    External["GBIF / SiBBr / ZooBank / ORCID / Crossref"]

    Browser --> Catalog
    Browser --> Proposal
    Browser --> Voting
    Browser --> Identity
    Browser --> Evidence
    Browser --> Admin
    Browser --> ReadAPI
    Catalog --> PG
    Proposal --> PG
    Voting --> PG
    Identity --> PG
    Evidence --> PG
    Admin --> PG
    ReadAPI --> PG
    Admin --> Queue
    Queue --> Ingest
    Ingest --> External
    Ingest --> Staging
    Ingest --> PG
```

No MVP, os módulos compartilham um deployment e o PostgreSQL, mas as regras de domínio ficam separadas. A ingestão é assíncrona; o worker grava afirmações de fonte e nunca escreve diretamente uma decisão de `TaxonomicOpinion`.
