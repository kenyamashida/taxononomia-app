# Interoperabilidade, governança e melhorias propostas

Este documento consolida melhorias derivadas de padrões e serviços existentes. Complementa os requisitos do MVP sem ampliar a plataforma para uma autoridade nomenclatural oficial. As propostas devem ser confirmadas no piloto, sobretudo regras científicas, políticas de privacidade e perfis de exportação.

## 1. Padrões para nomes, conceitos e ocorrências

### Usar cada padrão para o que ele descreve

- **Darwin Core (DwC):** intercâmbio de registros de ocorrência, eventos, organismos, identificações, localizações e metadados relacionados.
- **TDWG Taxon Concept Standard (TCS):** intercâmbio de nomes taxonômicos, conceitos, tipos nomenclaturais e mapeamentos entre conceitos.
- **Modelo de domínio interno:** continua sendo a fonte operacional das propostas, decisões, identidade e histórico da plataforma; deve ter mapeamentos explícitos para os padrões, em vez de copiar cegamente um esquema externo.

Não achatar um conceito em `scientificName`, nem interpretar `acceptedNameUsage` de uma checklist como a opinião local vigente. Conservar os valores verbatim e a autoridade/checklist de cada afirmação.

### IDs e versões

- Atribuir URL pública estável a cada conceito interno; não derivar ID do nome, que pode mudar ou ser reutilizado.
- Identificar separadamente opinião, versão de proposta, versão de política e release de dados.
- Manter IDs externos com namespace, fonte e validade temporal. Um ID de GBIF, ChecklistBank, SiBBr ou ZooBank nunca substitui a chave interna.
- Publicar metadados de release com data, versão do esquema, fontes, filtros, software/mapeamento e licença.
- Considerar DOI para snapshots/releases citáveis quando houver mecanismo de publicação e manutenção; não exigir DOI para cada objeto do domínio no MVP.

## 2. Integrações institucionais: referência sem delegar autoridade

### ZooBank

O ZooBank é o registro oficial do ICZN para dados de nomenclatura zoológica, incluindo publicações e atos nomenclaturais. Para o MVP:

- vincular LSID/URL e metadados externos de publicação/ato quando disponíveis;
- mostrar explicitamente que o registro é externo e manter link de resolução à fonte oficial;
- permitir indicar que não foi localizado um registro, sem concluir que o ato é inválido;
- não criar IDs que se pareçam com LSIDs oficiais, nem afirmar que a plataforma registra em nome da Comissão;
- manter a revisão da opinião taxonômica separada da disponibilidade/validade nomenclatural do nome.

### ORCID e identificação de especialistas

- Oferecer vinculação opcional por OAuth para obter um ORCID iD autenticado com consentimento explícito.
- Usar ORCID para desambiguar identidade e vincular obras/afiliações somente no escopo autorizado.
- Não usar ORCID, afiliação, quantidade de publicações ou reputação institucional isoladamente para provar especialidade ou atribuir peso.
- Guardar sinais usados na verificação com escopo, fonte, data e possibilidade de contestação; separar informação privada de perfil público.

### Outras checklists

Avaliar Catalogue of Life/ChecklistBank além de GBIF e SiBBr. A interface deve apresentar cada checklist como uma afirmação identificada e versionada. Não escolher automaticamente uma checklist global como verdade nem apagar divergências de fonte.

## 3. Qualidade, correspondência e incerteza

### O que avaliar

O pipeline deve distinguir:

- erro estrutural (por exemplo, campo obrigatório ausente ou data inválida);
- alerta de qualidade fornecido pela própria fonte;
- resultado de matching (exato, aproximado, não encontrado, ambíguo);
- incerteza científica/taxonômica;
- restrição de uso ou de divulgação.

Flags e ferramentas do GBIF podem informar os primeiros três itens. Não medem validade de evidência nem resolvem uma hipótese taxonômica.

### Requisitos para matching

Toda sugestão automática deve conservar:

- string verbatim e contexto original;
- autoridade/checklist, identificador e endpoint consultado;
- `matchType`, `confidence` ou campos equivalentes que o serviço realmente fornecer;
- algoritmo, parâmetros e versão do connector;
- motivo de aceitação automática ou de encaminhamento para revisão.

Match de baixa confiança não é vinculado silenciosamente a um conceito. Para liberar matching automático em um recorte, avaliar uma amostra rotulada por especialistas, registrar erros de falso positivo/falso negativo e definir limites aprovados para o uso específico. Mesmo um match de alta confiança não cria nem altera uma opinião.

## 4. Gestão de evidências e decisão revisável

- Estruturar evidências em afirmações: qual conclusão está sendo sustentada, por qual fonte, para qual escopo, com que método e limitações declaradas.
- Distinguir literatura primária, revisões, espécimes, ocorrências, dados moleculares e opinião de checklist; permitir fontes contraditórias.
- Registrar uma referência bibliográfica e localização citável (DOI, página, seção, tabela/figura) sem armazenar conteúdo protegido sem licença.
- Mostrar revisões, votos, racional, política aplicada, abstenções/quórum e recursos de forma apropriada à política de privacidade.
- Declarar conflitos de interesse numa etapa própria antes da revisão/voto; permitir recusa, avaliação de elegibilidade, contestação e recurso.
- Preservar voto/peso/política aplicados na rodada. Mudança posterior de perfil não recalcula decisões passadas.

Os princípios do COPE para conflitos em revisão científica são um ponto de partida, não uma regra taxonômica pronta; a política deve ser desenhada por especialistas e versionada.

## 5. FAIR, API e reutilização responsável

Planejar os dados para serem encontráveis, acessíveis, interoperáveis e reutilizáveis, para pessoas e máquinas:

- API de leitura documentada, paginada, versionada e com limites publicados;
- IDs resolvíveis e metadados com proveniência, fontes e datas;
- exportações padronizadas de ocorrências em Darwin Core e de dados taxonômicos mapeados a TCS;
- versão/release que permita reproduzir citações e comparações;
- contratos de licença e atribuição por conjunto e por derivado, com referência/DOI quando aplicável.

FAIR não significa necessariamente aberto: restrições legais, licença da fonte, dados pessoais ou sensibilidade ecológica podem limitar acesso. Expor metadados públicos quando possível, mesmo se o dado associado exigir acesso controlado.

## 6. Geoprivacidade e espécies sensíveis

Localização precisa pode facilitar coleta ilegal, perturbação ou dano a espécies vulneráveis. Adotar controles como requisito do domínio, não apenas como recurso visual:

- política de sensibilidade associada a táxon, local e fonte, com responsável e data de revisão;
- separar, quando permitido, coordenada de origem sob acesso restrito da geometria pública generalizada;
- aplicar política em interface, busca, API, mapas, cache, logs, downloads e exportação;
- respeitar generalização já aplicada pelo publicador e não tentar inferir coordenada original;
- registrar resolução aplicada e metodologia sem revelar o ponto protegido;
- permitir que a fonte imponha restrição mais forte que a política geral do produto.

Basear a implementação nas boas práticas do GBIF para generalização; testar vazamento por todas as superfícies públicas.

## 7. Roadmap das melhorias

| Prioridade | Entrega | Critério de saída |
|---|---|---|
| MVP — indispensável | IDs internos estáveis, proveniência, verbatim, modelos separados para uso/conceito/opinião e nenhuma mutação automática por sincronização. | Testes provam que import e matching não alteram opinião e não descartam a origem. |
| MVP — indispensável | Declaração de conflito, recusa/contestação e recurso vinculados à política versionada. | Fluxos funcionais e auditáveis testados com cenário de conflito realista. |
| MVP — indispensável | Política inicial de geoprivacidade e rights gate por dataset. | Fixtures sensíveis e de licença desconhecida não vazam nem são redistribuídas sem aprovação. |
| MVP — fundação | Mapeamento de campos e fixtures de Darwin Core para ocorrências e de TCS para conteúdo taxonômico. | Export/import de teste valida schema e preserva verbatim/IDs/proveniência. |
| MVP — referência | Linkagem opcional a ZooBank e ORCID, sem alegar autoridade/competência com base no link. | UI distingue fonte externa de validação/decisão local; OAuth usa consentimento e escopos mínimos. |
| Beta | API de leitura documentada, versionada, limites de taxa e exports selecionados. | Contratos públicos, paginação, proveniência e filtros de geoprivacidade testados. |
| Beta/seguinte | Checklists adicionais (incluindo Catalogue of Life/ChecklistBank) e comparação visual de opiniões. | Versões e divergências são preservadas, com cobertura/licença avaliada para piloto. |
| Seguinte | DOI de releases/snapshots citáveis e métricas avançadas de qualidade. | Processo de manutenção, retenção e citação acordado; não cria IDs órfãos. |

## 8. Referências consultadas

- [TDWG Darwin Core](https://dwc.tdwg.org/) — vocabulário e guias de intercâmbio de dados de biodiversidade.
- [TDWG Taxon Concept Standard](https://tcs.tdwg.org/) e [termos TCS](https://tcs.tdwg.org/terms/) — conceitos, nomes, tipos e mapeamentos taxonômicos.
- [ICZN ZooBank](https://www.iczn.org/ZooBank.html) e [Artigo 78 do Código](https://code.iczn.org/the-international-commission-on-zoological-nomenclature/article-78-powers-and-duties-of-the-commission/) — registro e papel da Comissão.
- [GBIF occurrence issues and flags](https://techdocs.gbif.org/en/data-use/occurrence-issues-and-flags) — flags de qualidade.
- [GBIF Species Lookup](https://tools.gbif.org/tools/species-lookup) — ferramenta de correspondência de nomes.
- [GBIF sensitive species best practices](https://docs.gbif.org/sensitive-species-best-practices/en/) — generalização de dados de localização.
- [ORCID: autenticar um ORCID iD](https://info.orcid.org/documentation/api-tutorials/api-tutorial-get-and-authenticated-orcid-id/) — OAuth e identificador autenticado.
- [COPE: conflicts of interest](https://publicationethics.org/cope-focus/conflicts-of-interest) — declaração e tratamento de conflitos na publicação/revisão.
- [Princípios FAIR](https://www.nature.com/articles/sdata201618) — encontrabilidade, acessibilidade, interoperabilidade e reutilização.
- [Catalogue of Life API](https://www.catalogueoflife.org/tools/api) — acesso a releases e checklists via ChecklistBank.
- [GBIF API Downloads](https://techdocs.gbif.org/en/data-use/api-downloads) — download e metadados de citação/DOI.
