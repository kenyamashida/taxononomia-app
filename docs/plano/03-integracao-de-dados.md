# Integração e governança de dados

## Objetivos

1. Inicializar o catálogo com usos taxonômicos do GBIF e fontes pertinentes do SiBBr.
2. Disponibilizar contexto de ocorrência sem transformar observações em opiniões taxonômicas.
3. Manter importação reproduzível, atribuída, licenciada, idempotente e corrigível.

## Fontes e limites

### GBIF

- Usar a **Taxon API** para consultar usos de nomes de checklists registradas e indexadas via ChecklistBank; guardar `datasetKey`, `taxonKey`/identificadores retornados, checklist/versionamento disponível, nome verbatim e dados normalizados.
- Para ocorrências, usar pesquisa paginada apenas para explorações pequenas; para ingestões grandes, preferir o fluxo assíncrono/download recomendado pela documentação GBIF.
- Guardar parâmetros de pesquisa, data, chave do download e DOI de citação quando houver. Respeitar licenças por dataset/registro e a orientação de citação do GBIF.
- O backbone é uma fonte de usos e correspondências, não o árbitro final do consenso da plataforma.

### SiBBr

- SiBBr integra conjuntos brasileiros de biodiversidade e atua no ecossistema GBIF; seus registros podem aparecer também no GBIF.
- Catalogar primeiro os datasets, formatos, identificadores, licenças e mecanismos de exportação disponíveis. Implementar adaptador de API/arquivo conforme a interface pública real; não presumir endpoint estável.
- Incluir os datasets escolhidos como fontes próprias, mesmo se também indexados no GBIF, para não perder atribuição e proveniência brasileira.
- Comparar e deduplicar com cautela: identificadores de ocorrência, dataset, instituição/coleção, catálogo do espécime e campos Darwin Core. Não fundir só por nome, coordenada e data.

### Artigos/referências

- DOI e Crossref ajudam a recuperar metadados; não garantem relevância, revisão por pares, validade do resultado ou direitos de texto integral.
- Guardar DOI/URL, título, autores, ano, relação da evidência com a proposta, trecho/resumo fornecido de forma permitida e quem anexou.
- Não fazer scraping de conteúdo protegido nem armazenar PDF sem direitos claros.

## Pipeline ETL/ELT

```text
Discover -> Fetch -> Raw/Staging -> Validate -> Normalize -> Match -> Publish
                \-> ImportRun + métricas + erros + checkpoint
```

1. **Discover:** selecionar conjuntos e critérios de escopo aprovados; registrar a versão/checklist.
2. **Fetch:** connector implementa paginação/download, timeout, user-agent descritivo e limites de taxa.
3. **Raw/Staging:** guardar payload ou manifesto de forma temporária e segura, com hash e timestamp; reter só o necessário.
4. **Validate:** schema/version, campos mínimos, licenças, identificadores, coordenadas e contagens.
5. **Normalize:** mapear Darwin Core e campos taxonômicos a um formato interno, sem descartar valor verbatim.
6. **Match:** mapear nome/usos para conceito com estratégia determinística e confiança. Casos ambíguos ficam sem match automático e vão para revisão.
7. **Publish:** transação idempotente grava afirmação de fonte; nenhum passo escreve em `TaxonomicOpinion` ou encerra proposta.
8. **Reconcile:** comparar totais, ausências e mudanças; remoção na origem marca dado como desatualizado/retirado, não apaga evidência histórica.

## Proveniência e esquema mínimo

Cada registro derivado mantém:

- `sourceSystem`, URL de origem, `datasetKey` e ID persistente da fonte;
- licença legível por máquina e texto/URL da atribuição requerida;
- DOI de dataset/download ou referência equivalente;
- data/hora de acesso, versão do conjunto/checklist e versão do connector;
- filtros/parâmetros do job, hash do payload bruto quando retido e estado da validação;
- nome original/verbatim, nome normalizado, chave correspondente e regra/confiança do matching;
- ligação ao registro original em vez de copiar campos não necessários.

Darwin Core é o formato de interoperabilidade de referência para ocorrências; preservar termos verbatim e a semântica da fonte.

## Idempotência, retries e atualização

- Chave natural por fonte+dataset+record ID; quando a fonte não oferece ID estável, marcar baixa confiança e criar política explícita de matching, nunca chavear somente por nome.
- Cada import é um `ImportRun` com `started`, `succeeded`, `partial`, `failed`, contagens, checkpoint e erros por registro.
- Retry com backoff exponencial limitado para falhas transitórias; erros permanentes vão para dead-letter/relatório acionável.
- Atualizações usam upsert de afirmações da fonte e preservam snapshots/histórico necessário para auditoria.
- Importação e matching devem ser determinísticos para uma versão de entrada e algoritmo; reprocessamentos não duplicam itens.
- Não fazer requisições massivas síncronas no request web; jobs podem pausar/retomar e limitar concorrência.

## Licenças, atribuição e privacidade

- Avaliar licença por dataset, não inferir que todos os dados de um portal têm a mesma licença.
- Registros sem licença/termos claros não são redistribuídos até revisão; a UI mostra a atribuição e citação requerida.
- Respeitar requisitos de DOI/citação de downloads GBIF; gerar referência de acesso correspondente.
- Respeitar generalização espacial já aplicada pela fonte; considerar ocultar ou reduzir precisão adicional para táxons/locais sensíveis.
- Não exibir campos pessoais de coletores nem documentos privados de verificação de pesquisadores sem necessidade/base adequada.

## Critérios de aceitação para integração

- Reexecutar o mesmo fixture/job gera zero duplicatas e mantém os mesmos IDs internos.
- Toda ocorrência renderizada mostra fonte e dataset; quando aplicável, licença/atribuição e DOI de download.
- Uma discrepância entre GBIF e SiBBr é preservada como usos/afirmações distintas com links de origem.
- Um erro de registro não interrompe um lote inteiro sem sinalização; o job termina com estado e relatório fiel.
- Uma nova versão de checklist cria nova versão de uso e não altera silenciosamente a opinião adotada.
- Registros com licença desconhecida, dados inválidos ou localização sensível seguem regra explícita e deixam trilha.
