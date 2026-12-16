# Process_Tracker
(Temporary Name)

Aplicação para consulta e acompanhamento de processos judiciais, com base nos
metadados públicos da DJEN.

## Objetivo

Centralizar a consulta de processos, identificar novos processos e movimentações
e manter um histórico local, sem depender de acessar manualmente o site de cada
tribunal.

## Status

🚧 Em desenvolvimento. Fase atual: backend de validação da API do Datajud.

## Funcionalidades

**Fase 1 (validação do backend)**
- [x] Consulta de processos por número via API do Datajud
- [ ] Leitura e modelagem dos metadados (classe, assuntos, órgão julgador, movimentos)
- [ ] Detecção de processos e movimentações novos
- [ ] Armazenamento local em banco próprio (SQLite)

**Fase 2 (frontend em JavaScript)**

- [ ] Tela de consulta: busca por número, visualização e opção de salvar
- [ ] Tela "Meus processos": lista com busca e filtros
- [ ] Tela de detalhe: dados do processo e histórico de publicações
- [ ] Avisos de carregamento, de erro e de consulta sem resultado
- [ ] Instalador para Windows


**Fase 3 (planejado)**
- [ ] Cálculo e armazenamento de prazos processuais

## Tecnologias

- Java
- API Pública do Datajud (Elasticsearch DSL)
- SQLite
- JavaScript
- HTML
- CSS

