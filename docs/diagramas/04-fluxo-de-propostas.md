# Fluxo de propostas e votação

## Máquina de estados

```mermaid
stateDiagram-v2
    [*] --> Rascunho
    Rascunho --> Revisao: submeter
    Rascunho --> Retirada: retirar
    Revisao --> AlteracoesSolicitadas: revisores pedem mudanças
    AlteracoesSolicitadas --> Revisao: nova revisão publicada
    Revisao --> ProntaParaVotacao: critérios processuais atendidos
    Revisao --> Retirada: retirar
    ProntaParaVotacao --> Revisao: reabrir por problema de revisão
    ProntaParaVotacao --> Votacao: iniciar rodada com política congelada
    Votacao --> Aceita: quórum + regra aprovam
    Votacao --> Rejeitada: quórum + regra rejeitam
    Votacao --> Inconclusiva: quórum ausente ou regra inconclusiva
    Votacao --> Suspensa: falha processual ou de integridade
    Suspensa --> Votacao: resolver incidente com trilha auditável
    Aceita --> Recurso: recurso admissível
    Rejeitada --> Recurso: recurso admissível
    Inconclusiva --> Revisao: nova evidência / proposta revisada
    Recurso --> Revisao: recurso aceito, reabre processo
    Recurso --> Encerrada: recurso negado ou expirado
    Aceita --> Encerrada
    Rejeitada --> Encerrada
    Inconclusiva --> Encerrada
    Retirada --> [*]
    Encerrada --> [*]
```

**Regra central:** publicar artigo, ocorrência ou atualização de checklist pode iniciar uma proposta, mas não muda a opinião vigente. Apenas o fechamento válido de uma rodada que cumpre a política pode criar uma nova opinião; resultado inconclusivo mantém a opinião anterior.

## Sequência — submissão até decisão

```mermaid
sequenceDiagram
    actor Autor
    actor Revisor as Especialista
    participant UI as Web
    participant API as API / Domínio
    participant DB as PostgreSQL
    participant Notif as Notificações

    Autor->>UI: Preenche proposta, justificativa e fontes
    UI->>API: Submeter nova revisão
    API->>API: Validar estrutura, permissões e referências
    API->>DB: Gravar proposta + revisão + evento de auditoria
    DB-->>API: IDs e versão
    API-->>UI: Estado ABERTA_PARA_REVISAO
    API->>Notif: Avisar revisores do escopo

    Revisor->>UI: Declarar conflito e revisar evidências
    UI->>API: Comentário / pedido de alteração / recomendação
    API->>DB: Gravar declaração, comentário e decisão de elegibilidade
    Autor->>UI: Publicar revisão atualizada
    UI->>API: Criar ProposalRevision N+1
    API->>DB: Persistir nova revisão imutável

    API->>DB: Abrir rodada com VotingPolicyVersion fixa
    Revisor->>UI: Registrar voto
    UI->>API: Votar (uma vez por usuário/rodada)
    API->>API: Validar prazo, elegibilidade, conflito e política
    API->>DB: Gravar voto + snapshot do peso
    API->>DB: Encerrar rodada e avaliar quórum (transação)
    alt Decisão aceita e quórum atingido
        API->>DB: Criar TaxonomicOpinion + relações + evento
    else Rejeitada ou inconclusiva
        API->>DB: Gravar resultado; preservar opinião vigente
    end
    API-->>UI: Resultado, racional, fontes e recurso possível
```

## Eventos auditáveis esperados

`ProposalSubmitted`, `RevisionPublished`, `ConflictDeclared`, `ConflictResolved`, `ReviewCommentAdded`, `VotingRoundOpened`, `VoteCast`, `VoteChanged`, `VotingRoundClosed`, `OpinionPublished`, `AppealOpened`, `AppealResolved`.

Cada evento deve registrar ator, timestamp, agregado/versão e campos necessários à auditoria. Não colocar conteúdo pessoal sensível no log geral.
