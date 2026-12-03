# Qualidade, segurança e operação

## Estratégia de testes

| Nível | Alvo | Casos que não podem faltar |
|---|---|---|
| Unidade | Regras de domínio e parsers | Transições inválidas, quórum ausente, pesos congelados, prioridade/nomes sem afirmar validade automática, normalização e licenças. |
| Integração | PostgreSQL, migrations, jobs | Constraints de voto, auditoria append-only, transação de encerramento, retry/idempotência e rollback. |
| Contrato | Adaptadores GBIF/SiBBr/Crossref/ZooBank/ORCID | Fixtures representativas, campos ausentes, paginação, respostas de erro, OAuth autorizado e mudanças de schema. |
| Interoperabilidade | Exportadores DwC/TCS | Validação de schema, round-trip dos identificadores, preservação verbatim/proveniência e comportamento com campos opcionais. |
| E2E | Fluxos principais no navegador | Proposta → comentários → votação → resultado; artigo contestador; usuário sem permissão; ocorrência com atribuição. |
| Acessibilidade | Componentes e fluxos | Navegação por teclado, labels, contraste, foco, tabelas e formulários; alvo WCAG 2.2 AA. |
| Carga | Catálogo, busca e importação | Paginação de ocorrências, hierarquia profunda, lote grande e concorrência de proposals/imports. |
| Aceitação científica | Especialistas do piloto | Distinção entre nome, táxon, opinião e ocorrência; referências corretas ao ICZN e fontes. |

Testes devem verificar contratos observáveis, não apenas reproduzir a implementação. Fixtures de fontes externas devem ser anonimizadas/redistribuíveis e conter indicação de versão/licença.

## Segurança e abuso

- Threat modeling antes de beta: contas falsas de especialistas, Sybil voting, manipulação de peso, brigading, spam, doxxing, exposição de coordenadas sensíveis, XSS em nomes/notas, SSRF no fetch de URLs, abuso de APIs e comprometimento de credenciais.
- Autorização server-side por comando/objeto; separar papéis de usuário, especialista, curador e admin; least privilege e MFA para operadores.
- Verificação automatizada não deve publicar documentos privados; guardar apenas sinais necessários, acesso restrito, retenção limitada e opção de contestação.
- Limitar taxa de login, submissões, comentários e votos; detecção/alerta de padrões anômalos sem substituir processo de revisão.
- Sanitizar conteúdo renderizado; validar URLs e impedir fetch de endpoints internos; não confiar em nomes/metadata de API externa.
- Gerenciar segredos fora do repositório; dependabot/alertas de dependência e varredura de secrets no CI.
- Trilhas auditáveis para mudanças de expertise, peso, política, voto, status, operação de importação e intervenção administrativa.
- Declarações de conflitos de interesse têm acesso e retenção definidos; o sistema registra a decisão de elegibilidade/recusa, seu responsável e fundamento sem expor dados privados desnecessários.
- Backups criptografados, restauração testada, acesso limitado e política documentada para dados pessoais.

## Privacidade e geodados

- Minimização de dados pessoais; perfil público configurável, email privado por padrão e documentação sobre a finalidade da verificação.
- Não mostrar documentos/correspondências de credenciais; conservar os dados mínimos que sustentam uma decisão e um prazo de retenção aprovado.
- Respeitar a precisão e restrições da fonte para espécies ameaçadas. A generalização deve ser coerente com as boas práticas do GBIF e aplicada a todos os caminhos de saída: UI, API, mapas, cache, logs, downloads e exportação.
- Separar dados restritos da representação pública generalizada, com autorização explícita; não enfraquecer a generalização já aplicada pela fonte.
- Tratar status de sensibilidade e resolução espacial como metadados de política, não modificar silenciosamente a coordenada original quando a licença permitir mantê-la.
- Revisar requisitos legais aplicáveis (incluindo LGPD) com responsável competente antes de beta pública; este plano não é parecer jurídico.

## Observabilidade

- Logs estruturados com request/job ID; nunca incluir tokens, documentos privados ou payloads pessoais em logs.
- Métricas de taxa de sucesso e atraso de imports, registros descartados por validação/licença, retries, latência/erros de APIs, filas, latência de catálogo e estado de propostas.
- Alertas de falha/atraso de imports, indisponibilidade, erros de aplicação, backup falho e crescimento anormal de filas.
- Painel de reconciliação: contagem por fonte/conjunto, versão, estado, atribuição e data de último sucesso.
- Runbooks para API externa fora, job preso, fonte alterada, credencial vazada, restauração, contestação de dados e retirada por licença.

## CI/CD e operação

- Branch protection e revisão obrigatória; checks automáticos de lint, format, typecheck, unit/integration tests, migration validation e dependency/security scan.
- Deploy separado por ambiente; migrations expansivas seguidas por migração de dados compatível, sem breaking migration combinada ao deploy inicial.
- Feature flags para votação pública, integrações e novos conectores durante piloto.
- Inicialmente usar backups gerenciados diários e testar restauração em staging; definir RPO/RTO com o piloto antes de prometer SLA.
- Deploy e importações devem ser reversíveis/pausáveis; sincronizar fonte nunca apaga o ledger de decisão.

## Requisitos não funcionais propostos

Alvos preliminares a validar com o piloto:

- Leitura de páginas de catálogo comuns: p95 até 1,5 s para consultas paginadas sob carga do piloto.
- Imports não bloqueiam UI, podem retomar de checkpoint e expõem progresso/erros.
- Nenhum voto ou decisão final é perdido em falha de aplicação durante commit transacional.
- Disponibilidade inicial é medida e reportada; não anunciar SLA antes de operação, capacidade e suporte estarem definidos.
- UI atende WCAG 2.2 AA nos fluxos principais, com foco na busca, proposta e votação.

## Pronto para beta quando

- Testes automatizados cobrem invariantes de domínio, fluxo de votação e ingestão idempotente.
- Restauração de backup foi exercitada e documentada.
- Revisão de segurança/privacidade e licença/atribuição aprovada.
- Nenhum registro publicado carece de fonte/proveniência conhecida.
- Amostras de exportação DwC/TCS passam validação de contrato; testes confirmam que dados geográficos restritos não vazam por APIs, cache ou downloads.
- Fluxo de conflito, recusa e recurso foi exercitado com especialistas e deixa trilha legível/auditável.
- Especialistas do piloto conseguem completar fluxos-chave e entender limites/estado dos dados.
- Processo de recurso, contato de suporte, correção de dados e indisponibilidade de fonte está publicado.
