# Requisitos e domínio

## Linguagem ubíqua

- **Nome científico:** string/nome usado em uma fonte, publicação ou ato; não identifica sozinho uma opinião ou conceito.
- **Uso de nome (`NameUsage`):** interpretação de um nome em uma checklist/versionamento de fonte. Pode divergir entre fontes.
- **Táxon (`TaxonConcept`):** conceito taxonômico adotado em uma opinião identificada e temporal, com relações hierárquicas explícitas.
- **Ato nomenclatural:** ato publicado que cria, altera ou afeta a disponibilidade/precedência de um nome, sujeito às regras do ICZN.
- **Opinião taxonômica:** hipótese sobre delimitação, validade, posição ou sinonímia de um táxon; não é sinônimo de nomenclatura.
- **Proposta:** alteração submetida à comunidade; pode receber várias revisões, comentários, evidências e votos.
- **Evidência:** artigo, catálogo, espécime, ocorrência ou outra fonte com uma afirmação específica e proveniência.
- **Ocorrência:** registro de organismo observado/coletado em lugar e tempo; não é, isoladamente, uma decisão taxonômica.
- **Especialidade:** escopo taxonômico em que a experiência do perfil foi verificada e pode influenciar a elegibilidade/peso.

## Requisitos funcionais

| ID | Requisito |
|---|---|
| FR-01 | Pesquisar por nome científico, sinônimo, identificador externo e, quando disponível, nome comum. Exibir a fonte do nome. |
| FR-02 | Exibir conceito, posição, sinônimos, usos divergentes, ocorrências agregadas, citações e histórico sem fundir as categorias. |
| FR-03 | Criar proposta versionada para os atos previstos no MVP, com justificativa, evidências, conflito declarado e diffs legíveis. |
| FR-04 | Comentar, solicitar alterações, aprovar para votação, encerrar, retirar ou recorrer uma proposta conforme transições válidas. |
| FR-05 | Aplicar elegibilidade, quórum e peso definidos por uma versão imutável da política; registrar o cálculo usado. |
| FR-06 | Impedir que artigo, ocorrência ou sincronização externa altere diretamente a opinião vigente. |
| FR-07 | Exibir o que é regra nomenclatural, interpretação taxonômica comunitária ou dado de uma fonte externa. |
| FR-08 | Consultar autoria, timestamps e histórico de mudança em propostas e registros de decisão. |
| FR-09 | Permitir que usuário conteste credenciais, peso atribuído, conflito de interesse ou correspondência taxonômica. |
| FR-10 | Importar dados em lotes observáveis, repetíveis e retomáveis, isolando falhas por conjunto/job. |
| FR-11 | Oferecer identificadores persistentes e exportações/API que preservem versões e proveniência, usando Darwin Core para ocorrências e mapeamentos TCS para conceitos e nomes quando aplicável. |
| FR-12 | Exibir qualidade e confiança das correspondências automatizadas, guardar o valor original e encaminhar ambiguidades para revisão em vez de escolher silenciosamente uma classificação. |
| FR-13 | Permitir declaração de conflitos de interesse, recusa/impugnação de participação e recurso com histórico de resolução. |
| FR-14 | Respeitar restrições de localização sensível e termos por conjunto em telas, downloads e API pública. |

## Regras de domínio e invariantes

1. **Separação de fatos e opiniões:** ingestão externa cria/atualiza `NameUsage`, `Dataset` e `Occurrence`; não grava uma decisão comunitária.
2. **Histórico preservado:** uma decisão nova supersede a opinião vigente; não sobrescreve ou apaga seu conteúdo anterior.
3. **Proposta não altera o status vigente:** só uma decisão final validada gera nova opinião efetiva. Sem quórum significa inconclusivo/pendente.
4. **Política reproduzível:** a proposta registra versão da política, elegibilidade, pesos e parâmetros efetivamente aplicados.
5. **Voto único por identidade:** no máximo um voto ativo de uma pessoa por rodada; alterações de voto antes do fechamento geram evento auditável.
6. **Conflitos:** elegibilidade e eventual recusa por conflito são explicitadas; a regra deve ser aplicada consistentemente.
7. **Escopo do ICZN:** aplicar nomenclatura zoológica aos nomes pertinentes ao Código. A plataforma pode oferecer validações estruturais e referências a artigos, mas não alegará decidir automaticamente todos os casos de disponibilidade, prioridade ou exceção.
8. **Extensibilidade:** modelar o código/autoridade nomenclatural associado ao nome para permitir outros códigos sem tratá-los como regras do ICZN.
9. **Proveniência:** um registro importado sempre mantém fonte, dataset, ID de origem, licença, timestamp e método/versão de ingestão.
10. **Direitos de dados:** não exibir/publicar um registro se os direitos e atribuição necessários não puderem ser determinados e cumpridos.
11. **Padrões sem acoplamento:** usar TCS e Darwin Core como contratos de interoperabilidade; o modelo interno pode acrescentar campos, mas deve documentar os mapeamentos e preservar termos verbatim.
12. **ZooBank como registro externo:** associar LSIDs/URLs de publicações e atos nomenclaturais quando existentes; não emitir identificadores que pareçam registros oficiais do ICZN nem substituir o ZooBank.
13. **Identidade não é competência:** ORCID autenticado pode desambiguar a identidade e ligar obras declaradas/publicadas; não comprova sozinho expertise, credencial ou elegibilidade para votar.
14. **FAIR com direitos:** metadados e objetos devem ser encontráveis e interoperáveis, mas “FAIR” não significa que todo dado seja aberto; licenças, privacidade e sensibilidade continuam a restringir acesso/reuso.
15. **Conflito tratado antes do voto:** conflito declarado deve ser avaliado segundo política versionada, com decisão de elegibilidade/recusa e possibilidade de contestação; não presumir que todo conflito invalida automaticamente o voto.

## Máquina de estados da proposta

```text
RASCUNHO -> ABERTA_PARA_REVISAO -> PRONTA_PARA_VOTACAO -> EM_VOTACAO
    |                |                        |                  |
 RETIRADA        ALTERACOES                 RETIRADA       ACEITA / REJEITADA /
                 SOLICITADAS                               INCONCLUSIVA
                                                               |
                                                             RECURSO
```

- Todas as transições são validadas no domínio, com ator e justificativa.
- `ACEITA`/`REJEITADA` exigem rodada encerrada e quórum conforme política.
- `INCONCLUSIVA` não muda a opinião vigente; pode permitir nova rodada ou proposta revisada.
- Recurso cria um caso relacionado e não apaga resultado anterior. Critério de recurso (nova evidência, erro processual ou ambos) é uma decisão pendente.

## Política de votação: contrato, não números pré-definidos

Para evitar decisões arbitrárias, definir e versionar antes do piloto:

- composição e elegibilidade do eleitorado por escopo taxonômico;
- nível de especialidade e peso limitado por eleitor, com justificativa legível;
- quórum (contagem de especialistas e/ou peso), maioria e tratamento de abstenção;
- janela de votação, prorrogação, empate e fechamento sem quórum;
- conflitos de interesse, recusa/impugnação e recurso;
- se os votos individuais são públicos imediatamente ou só após o fechamento.

**Recomendação inicial:** peso limitado e não linear para evitar que uma pessoa domine a decisão; quórum separado da maioria ponderada; não atribuir peso só pela contagem de publicações; congelar a política/peso no início da rodada; publicar racional agregado e permitir auditoria. Valores exatos devem ser decididos com especialistas do piloto.

## Critérios de aceitação funcional

- Um visitante consegue distinguir opinião vigente, nome usado por cada fonte, histórico e ocorrências.
- Uma proposta de mudança aceita cria nova versão e preserva a anterior com link de recurso.
- Um artigo anexado a uma contestação abre revisão, mas nenhuma alteração ocorre antes do processo decisório.
- Uma rodada sem quórum termina como inconclusiva e mantém a opinião vigente.
- A tela de resultado mostra a política, contagem elegível, votos computados, pesos aplicados e fontes, respeitando a política de privacidade de voto.
- Um resultado exportado mantém identificador, versão, ligações a fontes e correspondências; valores restritos não aparecem em endpoints públicos.
- Correspondência automática de nome com baixa confiança não atualiza a opinião vigente nem perde o nome verbatim.
