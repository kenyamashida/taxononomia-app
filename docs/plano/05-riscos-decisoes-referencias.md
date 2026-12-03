# Riscos, decisões e referências

## Registro de riscos

| ID | Risco | Impacto | Mitigação / sinal de alerta |
|---|---|---|---|
| R-01 | Usuários confundirem regra de nomenclatura com consenso sobre delimitação do táxon | Alto | UI e modelo separam nome, uso, ato e opinião; validação por especialistas. |
| R-02 | Peso automático privilegia volume de publicações, instituição ou grupo dominante | Alto | Explicar sinais, limitar peso, revisar viés, contestação humana e simulação no piloto. |
| R-03 | Votação coordenada ou identidades duplicadas | Alto | Identidade verificada, voto único, rate limits, conflito/recusa, alertas e auditoria. |
| R-04 | Artigo/ocorrência de baixa qualidade dispara decisão prematura | Alto | Evidência inicia proposta, nunca altera status automaticamente; revisão e quórum obrigatórios. |
| R-05 | Importação de GBIF e SiBBr duplica ou distorce registro | Médio/alto | Chaves de origem, staging, matching explícito, preservação da fonte e relatório de discrepância. |
| R-06 | Licença/atribuição não seguida | Alto | Rights gate por conjunto, bloqueio de publicação ambígua, atribuição visível e citação DOI. |
| R-07 | Fonte muda schema/indisponível | Médio | Connector isolado, contract tests, retries, circuit breaker/pausa, alertas e fallback para dados existentes. |
| R-08 | Coordenadas revelam espécie/local sensível | Alto | Herança de generalização, revisão de sensibilidade e controle de precisão na apresentação. |
| R-09 | Divergência entre códigos, checklists e decisões formais | Alto | Registrar autoridade e versão, nunca sobrescrever opiniões; referenciar artigos/atos e revisão humana. |
| R-10 | Escopo amplo impede entrega e governança | Médio | MVP apenas zoológico, recorte de datasets e piloto limitado definidos antes da ingestão pública. |
| R-11 | Publicação pública de plano sem licença explícita | Médio | Decidir licença do repositório antes de reutilização/implementação; visibilidade pública não concede licença de copyright. |
| R-12 | Fonte de matching ou checklist é confundida com decisão da comunidade | Alto | Mostrar fonte, método, confiança e versão; preservar afirmações separadas e proibir mutação automática de opinião. |
| R-13 | Dados sensíveis vazam por API/exportação apesar de ocultação na interface | Alto | Política central aplicada a todas as superfícies, testes de não vazamento, cache consciente e revisão de geoprivacidade. |
| R-14 | Identificador ORCID ou volume de publicações é tratado como certificação de especialista | Alto | ORCID serve à desambiguação/autenticação; expertise tem sinais, escopo, validação e recurso próprios. |
| R-15 | Padrões de exportação descartam semântica/proveniência da fonte | Médio/alto | Perfis DwC/TCS documentados, campos verbatim preservados e testes de round-trip/contrato. |

## Decisões pendentes (com proposta)

| Tema | Proposta para discutir no piloto | Dono da decisão |
|---|---|---|
| Licença deste repositório e código futuro | Escolher licença explícita antes de adicionar código; documentos públicos não implicam licença automática. | Autor/maintainers |
| Recorte de dados inicial | Selecionar checklist e conjuntos SiBBr/GBIF por táxons e cobertura; não importar tudo sem análise de volume/licença. | Curadores de dados |
| Voto público ou oculto | Votos ocultos até encerramento, resultado/racional públicos depois; avaliar com especialistas para reduzir pressão social. | Governança científica |
| Peso de expertise | Peso limitado por escopo e evidências verificáveis; publicação count não é proxy único. | Comitê científico/piloto |
| Quórum/maioria/empate/recurso | Definir política versionada com cenários simulados antes de ativar votação. | Governança científica |
| Verificação de especialista | Sinais automatizados e explicáveis; tratamento de nomes homônimos, ORCID/perfis e revisão de contestação. | Produto/curadoria |
| Conflito de interesse | Definir categorias, momento de declaração, critérios de recusa, acesso às declarações e recurso. | Governança científica |
| Privacidade de coordenadas | Categorias de sensibilidade, precisão padrão e processo de exceção. | Curadoria/segurança |
| Perfil de exportação | Definir as versões dos perfis Darwin Core/TCS, formatos e política de versionamento; começar com campos essenciais. | Engenharia de dados |
| Identificadores persistentes | URLs estáveis por conceito/opinião; decidir se e quando publicar releases de dados com DOI. | Produto/engenharia |
| Escopo geográfico e idiomas | Validar se primeiro piloto privilegia dados brasileiros/português, sem reduzir cobertura do modelo global. | Produto/piloto |
| Integração SiBBr | Confirmar formatos/exportações estáveis e dataset keys disponíveis em discovery; construir adaptador adequado. | Engenharia de dados |
| SLA/RPO/RTO | Definir com custo e capacidade do piloto; medir antes de assumir compromisso público. | Operação |

## Hipóteses a validar

- Especialistas aceitarão participar se o fluxo publicar critério, conflito, referências e histórico.
- Os identificadores de origem do GBIF/SiBBr permitem matching útil sem impor uma única taxonomia.
- A verificação automatizada pode sugerir escopo/nível de expertise de modo explicável, sem tornar a contagem de papers um proxy injusto.
- Os conceitos e mapeamentos de fontes existentes podem ser expressos em TCS/Darwin Core sem perda relevante ou semântica enganosa.
- Um processo de declaração/recusa de conflito pode ser aplicado sem desestimular revisores nem introduzir exposição indevida de dados pessoais.
- Comunidade consegue definir pesos e quórum transparentes; casos sem consenso podem ficar como inconclusivos sem prejudicar uso do catálogo.

## Referências oficiais

- [ICZN — Code Online](https://www.iczn.org/the-code/the-code-online/) e [texto do Código](https://code.iczn.org/): escopo e regras de nomenclatura zoológica.
- [ICZN — Introdução](https://code.iczn.org/introduction/): princípios do Código e estabilidade/universalidade.
- [ICZN — Artigo 23, princípio da prioridade](https://code.iczn.org/validity-of-names-and-nomenclatural-acts/article-23-principle-of-priority/).
- [GBIF — Taxon API / documentação técnica](https://techdocs.gbif.org/en/openapi/): taxa como usos de nomes associados a checklists indexadas.
- [GBIF — API de ocorrências e downloads](https://techdocs.gbif.org/en/openapi/): busca e fluxos de download assíncrono.
- [GBIF — orientações de citação](https://www.gbif.org/citation-guidelines): citação de datasets e downloads, com DOI quando aplicável.
- [GBIF.org](https://www.gbif.org/): portal de dados de biodiversidade.
- [SiBBr — O que é GBIF](https://www.sibbr.gov.br/page/o-que-e-gbif.html): rede, dados abertos e Darwin Core.
- [SiBBr — portal](https://sibbr.gov.br/) e [catálogo de datasets](https://collectory.sibbr.gov.br/collectory/public/datasets): fontes e conjuntos brasileiros.
- [TDWG — Darwin Core](https://dwc.tdwg.org/): vocabulário de intercâmbio para ocorrências e dados de biodiversidade.
- [TDWG — Taxon Concept Standard](https://tcs.tdwg.org/) e [termos TCS](https://tcs.tdwg.org/terms/): conceitos, nomes, tipos nomenclaturais e mapeamentos entre conceitos.
- [ICZN — ZooBank](https://www.iczn.org/ZooBank.html) e [Artigo 78](https://code.iczn.org/the-international-commission-on-zoological-nomenclature/article-78-powers-and-duties-of-the-commission/): registro oficial zoológico e poderes/deveres da Comissão.
- [GBIF — occurrence issues and flags](https://techdocs.gbif.org/en/data-use/occurrence-issues-and-flags): indicadores de problemas de qualidade em registros.
- [GBIF — Species Lookup](https://tools.gbif.org/tools/species-lookup): ferramenta de matching de nomes; resultado é correspondência de backbone, não decisão da plataforma.
- [GBIF — boas práticas para dados sensíveis](https://docs.gbif.org/sensitive-species-best-practices/en/): generalização e acesso a localizações de espécies sensíveis.
- [COPE — conflicts of interest](https://publicationethics.org/cope-focus/conflicts-of-interest): princípios para declarar e gerir conflitos na revisão/decisão científica.
- [ORCID — autenticar um ORCID iD](https://info.orcid.org/documentation/api-tutorials/api-tutorial-get-and-authenticated-orcid-id/): consentimento OAuth e identificação autenticada.
- [Princípios FAIR](https://www.nature.com/articles/sdata201618): dados encontráveis, acessíveis, interoperáveis e reutilizáveis.
- [Catalogue of Life — API](https://www.catalogueoflife.org/tools/api): consulta de releases e checklists via ChecklistBank.
- [GBIF — API Downloads](https://techdocs.gbif.org/en/data-use/api-downloads): downloads e informações para citação/DOI.

## Registro de mudanças do plano

- **2026-12-02:** definido MVP zoológico; ICZN como referência normativa para nomenclatura, votos para decisões taxonômicas; artigos iniciam revisão sem derrubar automaticamente; pesos por expertise verificada; dados iniciais GBIF e SiBBr incluem usos taxonômicos e ocorrências; stack proposta Next.js/TypeScript, PostgreSQL/Prisma, Auth.js e worker de ingestão.
- **2026-12-03:** adicionados mapeamentos TCS/Darwin Core, referências ao ZooBank, qualidade/matching explicável, identificadores persistentes e exportações FAIR, gestão explícita de conflitos de interesse, autenticação ORCID sem inferir competência e controles de geoprivacidade para todas as superfícies de saída.
