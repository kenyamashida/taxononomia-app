# Ingestão de dados e implantação

## Sequência — ingestão externa

```mermaid
sequenceDiagram
    participant Scheduler as Agendador / Curador
    participant Worker as Import Orchestrator
    participant Source as GBIF / SiBBr
    participant Stage as Staging
    participant Validator as Validador / Matcher
    participant DB as PostgreSQL
    participant Audit as Métricas e auditoria

    Scheduler->>Worker: Solicitar importação versionada
    Worker->>DB: Criar ImportRun (RUNNING)
    Worker->>Source: Listar dataset / requisitar página ou download
    Source-->>Worker: Registros + metadados de fonte/licença
    Worker->>Stage: Salvar lote/manifesto com hash e checkpoint
    Worker->>Validator: Validar schema, licença, qualidade e identificadores
    Validator-->>Worker: Flags, erros e registros válidos
    Worker->>Validator: Matching com nome/conceito
    Validator-->>Worker: Match, método, confiança ou AMBIGUOUS
    alt Match determinístico dentro da política
        Worker->>DB: Upsert NameUsage/Occurrence/ConceptMapping
    else Correspondência ambígua
        Worker->>DB: Registrar pendência de curadoria; preservar verbatim
    end
    Worker->>DB: Registrar erros, contagens e status do job
    Worker->>Audit: Emitir métricas e alertas
    Note over Worker,DB: Não criar ou atualizar TaxonomicOpinion
    Worker-->>Scheduler: SUCCEEDED / PARTIAL / FAILED
```

Jobs são retomáveis e idempotentes por chave da fonte. Um erro de registro não deve virar sucesso silencioso nem exigir reiniciar o lote inteiro. Dados sem licença/atribuição clara aguardam liberação; falhas e flags ficam disponíveis para revisão.

## Implantação lógica e limites de confiança

```mermaid
flowchart TB
    subgraph Public["Zona pública / Internet"]
        Browser["Visitantes, contribuidores e especialistas"]
        ExternalAPIs["GBIF / SiBBr / ZooBank / ORCID / Crossref"]
    end

    subgraph Edge["Borda gerenciada"]
        CDN["CDN / proteção de tráfego"]
    end

    subgraph AppZone["Zona de aplicação"]
        Web["Web + API"]
        Worker["Worker isolado"]
        Queue["Fila persistida / agendador"]
    end

    subgraph Restricted["Zona de dados restrita"]
        DB[("PostgreSQL gerenciado")]
        Staging["Armazenamento temporário"]
        Secrets["Gestor de segredos"]
        Backups["Backups criptografados"]
    end

    Browser --> CDN --> Web
    Web --> DB
    Web --> Queue
    Queue --> Worker
    Worker --> ExternalAPIs
    Worker --> Staging
    Worker --> DB
    Secrets -. credenciais .-> Web
    Secrets -. credenciais .-> Worker
    DB --> Backups
    Staging -. expiração / retenção .-> Backups
```

## Controles de segurança associados

- Web/API e worker usam credenciais separadas e privilégio mínimo; worker não aceita comandos arbitrários do usuário.
- Segredos de API/OAuth ficam no gestor de segredos, nunca em código, logs ou fixtures.
- Coordenadas precisas e dados de verificação têm acesso restrito; CDN, cache, busca, logs e exportações não podem contornar a política de geoprivacidade.
- Staging tem retenção e limites definidos; backups não devem prolongar retenção de dados pessoais além da política aprovada.
- Autenticação de usuário, autorização de domínio e integração OAuth são controles distintos; ORCID não concede papel de especialista automaticamente.
- Restaurar backups deve ser testado; incidente de integridade em uma votação suspende o encerramento até reconciliação auditável.
