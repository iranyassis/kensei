# CIC — Centro de Inteligência Cibernética

O CIC é uma proposta de plataforma integrada para apoio à Gestão de Segurança da Informação, Inteligência Cibernética, Governança, Gestão de Riscos, Monitoramento Contínuo e resposta a incidentes, utilizando Inteligência Artificial como elemento central.

Este repositório reúne a base inicial da solução desenvolvida no contexto do programa Kensei AI Foundations 2026, com foco em experiência executiva, automação, dashboards e arquitetura preparada para evolução para cenários reais de cibersegurança.

## Visão geral

A plataforma foi idealizada para conectar operação, governança e inteligência em um único ambiente, permitindo visualizar riscos, apoiar decisões e estruturar uma base sólida para integração com SGSI, ISO 27001, LGPD e boas práticas de segurança.

## Objetivos

- apoiar a gestão de segurança da informação e riscos;
- oferecer uma visão operacional consolidada para decisões executivas;
- integrar automações e inteligência artificial à rotina de governança e operação;
- preparar a solução para futuras integrações com SOC, CTI e resposta a incidentes.

## Arquitetura da solução

A solução atual está organizada em:

- frontend web em React + Vite;
- backend de integração com Google Apps Script;
- camada de dados apoiada em planilhas para prototipagem e demonstração;
- interface executiva com dashboards, auditoria, riscos e compliance.

Mais detalhes podem ser encontrados em [docs/arquitetura.md](docs/arquitetura.md).

## Principais funcionalidades

- Dashboard executivo com métricas operacionais
- Visualização do estado de posições e corredores
- Cadastro de nova carga com sugestão de alocação inteligente
- Registro de auditoria operacional
- Painel de riscos e compliance
- Interface responsiva com foco em experiência executiva

Mais detalhes em [docs/funcionalidades.md](docs/funcionalidades.md).

## Tecnologias utilizadas

- React
- Vite
- JavaScript
- Google Apps Script
- Google Sheets
- HTML/CSS
- IA e automação como inspiração de arquitetura para evolução futura

## Estrutura do projeto

```text
.
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── services/
├── docs/
├── public/
├── package.json
├── vite.config.js
├── appsscript.json
├── Code.gs
├── api.gs
├── config.gs
└── README.md
```

## Como executar localmente

1. Instale as dependências:

```bash
npm install
```

2. Inicie o ambiente de desenvolvimento:

```bash
npm run dev
```

3. Acesse a aplicação em:

```text
http://localhost:3000/
```

## Roadmap de evolução

- integração com IA generativa e agentes
- automações com n8n
- módulos de SOC, CTI e gestão de incidentes
- dashboards em tempo real
- expansão para conformidade com ISO 27001, NIST e LGPD

Mais detalhes em [docs/roadmap.md](docs/roadmap.md).

## Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE).
