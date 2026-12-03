# Visão e roadmap

## Problema

Dados de biodiversidade e opiniões taxonômicas estão distribuídos por catálogos, artigos e bases de dados. Uma mudança publicada pode ser difícil de acompanhar, comparar com a nomenclatura formal e contestar com transparência. A plataforma pretende reunir propostas, evidências, especialistas e histórico de decisões em um fluxo rastreável.

## Visão do produto

Construir um espaço de colaboração para navegar por táxons, comparar usos taxonômicos de diferentes fontes e revisar propostas com evidências citadas. O padrão de interação é inspirado em revisão de pull requests: uma proposta é versionada, recebe revisão técnica e votação conforme política explícita, e termina em uma decisão auditável.

## Escopo do MVP

**Incluído**

- Zoologia, cobrindo espécies, subespécies, gêneros e níveis regulados pelo ICZN.
- Catálogo navegável de táxons, nomes, sinônimos, relações hierárquicas e fontes.
- Propostas para criar, renomear, recombinar, sinonimizar, dividir, fundir ou contestar uma classificação.
- Citações de artigos e fontes; submissão de evidências e comentários de revisão.
- Perfil de especialista e áreas de atuação; verificação automatizada baseada em sinais documentáveis, com contestação de resultados ambíguos.
- Votos ponderados por especialidade, com política e pesos congelados e registrados para cada rodada.
- Importação inicial de usos taxonômicos e registros de ocorrência do GBIF e de conjuntos pertinentes do SiBBr.
- Intercâmbio alinhado a Darwin Core para ocorrências e ao TDWG Taxon Concept Standard (TCS) para nomes, conceitos, tipos e mapeamentos; identificadores externos e ZooBank são referências, não autoridade local automática.
- Atribuição explícita de proveniência e qualidade/matching explicável, com revisão humana para correspondências ambíguas.
- Interface em português, com nomes científicos e fontes originais preservados.

**Fora do MVP**

- Afirmar ser autoridade taxonômica oficial, substituir o ICZN ou deliberar em nome da Comissão.
- Cobrir imediatamente plantas, fungos e todos os demais grupos; a extensão fica prevista no modelo.
- Criar uma nova base primária de ocorrências ou hospedar cópias integrais dos artigos.
- Alterar status automaticamente quando surge um artigo, um registro de ocorrência ou uma nova versão de um backbone.
- Monetização, aplicativos móveis nativos e ferramentas analíticas geoespaciais avançadas.

## Atores e objetivos

| Ator | Objetivo |
|---|---|
| Visitante | Pesquisar um nome, entender o status e consultar fontes e histórico. |
| Contribuidor | Abrir ou atualizar uma proposta com justificativa e evidências reproduzíveis. |
| Especialista | Revisar, comentar, declarar conflitos e votar em propostas na sua área. |
| Curador | Resolver casos de identidade/credencial ambíguos, moderar abuso e administrar exceções operacionais. |
| Importador | Sincronizar fontes externas sem sobrescrever decisões comunitárias ou apagar proveniência. |

## Jornadas principais

### Criar ou alterar táxon

1. Contribuidor encontra o nome ou conceito existente e abre uma proposta.
2. Sistema valida campos estruturais, procura nomes semelhantes e mostra os usos importados relevantes.
3. Contribuidor descreve o ato taxonômico pretendido e anexa evidências/citações.
4. Especialistas comentam; o autor pode publicar revisões versionadas.
5. Curador confirma que a proposta está pronta para votação, sem julgar sozinho o mérito científico.
6. Votação encerra conforme quórum e política versionada; o resultado cria nova opinião taxonômica e mantém a anterior no histórico.

### Artigo contestando uma classificação

1. Usuário liga um artigo e explica qual opinião/táxon ele contesta.
2. Uma proposta de revisão é criada; o estado atual continua vigente enquanto a proposta está aberta.
3. Revisores avaliam evidência e escopo; qualquer nova conclusão exige a política normal de revisão e votação.
4. Se faltar quórum, o resultado é inconclusivo/pendente, não uma rejeição automática.

### Ingestão de fonte

1. Um job identifica a fonte, versão, conjunto, licença e parâmetros da importação.
2. Registros são carregados para staging, normalizados e validados.
3. Correspondências com conceitos existentes são propostas com nível de confiança e identificadores de origem.
4. Divergências ficam visíveis como usos/opiniões da fonte, não são silenciosamente convertidas em consenso local.

## Fases e dependências

As fases são marcos de capacidade, sem estimativas de calendário.

1. **Descoberta e governança:** revisar o domínio com zoólogos/sistematas, fechar políticas de votação e de identidade, selecionar piloto e limites de dados.
2. **Fundação:** monólito modular, autenticação, perfil, catálogo e modelo de dados auditável.
3. **Fluxo colaborativo:** propostas, evidências, comentários, revisão, votação e histórico.
4. **Dados externos e interoperabilidade:** importadores GBIF/SiBBr, staging, proveniência, licenças, deduplicação, validação/matching explicáveis e exportação inicial padronizada.
5. **Piloto fechado:** importar recorte escolhido, testar com especialistas, auditar erros de atribuição, critérios de verificação, conflitos de interesse, privacidade geográfica, usabilidade e resultados de votação.
6. **Beta pública:** publicar apenas após critérios de aceitação, suporte a correções/recursos, API documentada e operação de backup/restauração.

**Caminho crítico:** domínio e governança → modelo versionado → fluxos e política de votação → importação inicial e atribuição → piloto.

## Medidas de sucesso do piloto

- Toda decisão publicada possui proposta, política de votação, fontes, resultado e histórico consultável.
- Importações podem ser repetidas sem duplicar registros ou substituir decisões locais.
- 100% dos registros externos apresentados ao público têm fonte, identificador e metadados de licença/atribuição conhecidos; os não conformes ficam bloqueados ou claramente indisponíveis.
- Especialistas conseguem identificar em testes a diferença entre nome nomenclatural, conceito taxonômico e observação de ocorrência.
- Casos sem quórum, com conflito ou sob recurso não produzem mudança silenciosa de status.
- Usuários conseguem identificar correspondências automatizadas e sua confiança, e diferenciar registros de fontes de opiniões adotadas pela comunidade.
- Exportações mantêm identificadores, versão da fonte, proveniência e condições de uso; coordenadas protegidas não são expostas por exportação pública.
- Métricas quantitativas de adoção e latência são definidas com a comunidade piloto, não otimizadas antes de observar uso real.
