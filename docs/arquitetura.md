# Arquitetura da solução

A plataforma CIC foi concebida como uma experiência de governança e operação cibernética, com foco em:

- interface executiva para visualização de dados e riscos;
- fluxo de cadastro e análise de cargas/ativos;
- integração com serviços de backend via Apps Script;
- base preparada para expansão com IA, automações e integrações com SGSI.

## Componentes principais

- Frontend: React + Vite
- Backend: Google Apps Script
- Persistência: Google Sheets via Apps Script
- Interface: painel executivo com visão operacional e de compliance

## Fluxo de execução

1. O usuário acessa a interface web.
2. O frontend consome endpoints expostos pelo backend.
3. O backend retorna dados mockados ou provenientes de planilhas.
4. A aplicação exibe dashboards, riscos e sugestões operacionais.

## Evolução prevista

- integração com APIs de IA;
- automações via n8n;
- dashboard de Threat Intelligence;
- rastreio de ativos e incidentes;
- integração com ISO 27001, LGPD e NIST.
