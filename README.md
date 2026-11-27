# Maelson M. Lima

Arquiteto de plataformas de IA para privacidade e proteção de dados. Construo, na
**[Bravonix](https://github.com/Bravonix-Privacy-Intelligence) / LGPDNOW**, a plataforma que ajuda
empresas a cumprir a LGPD com agentes de IA, bases de conhecimento seguras e módulos de
conformidade. Mais de 15 anos entre engenharia de software, dados e gestão de projetos.

📍 Campina Grande, PB · 🌐 [manalyticsai.com](https://manalyticsai.com)

---

## O que construo hoje

Os sistemas da plataforma são privados (código de produto e dados de clientes). Em resumo:

- **BravoCore — motor de agentes e de bases de conhecimento.** Os módulos registram os próprios
  agentes (prompt, ferramentas, formato da resposta) e executam sob demanda, com isolamento por
  empresa, auditoria de toda chamada e webhooks. Bases de conhecimento com busca vetorial,
  controle de acesso por base e por documento, e entrada rígida de arquivos: tipo checado pelo
  conteúdo, sem macro, sem PDF ativo, contra bomba de compressão e com antivírus.
- **Módulos de conformidade LGPD** sobre o motor: Maturidade LGPD, Governança Documental (com
  assinatura digital ICP-Brasil e lacre pós-quântico), Inventário de dados e Framework de
  conformidade, integrados por identidade única (Keycloak) e troca de token.
- **BravoCode** — gateway de IA compatível com a API da OpenAI e CLI de desenvolvimento assistido.

## Como trabalho

- Especificação antes do código: decisões em ADR, cenários BDD, testes falhando antes da
  implementação.
- Segurança e privacidade desde o desenho (LGPD, menor privilégio, dado pessoal cifrado,
  auditoria).
- Entrega contínua em Kubernetes com GitOps.

## Tecnologias

- **Back-end:** Python · Django / DRF · Celery · FastAPI · PostgreSQL + pgvector · Redis
- **IA:** LLMs (OpenAI, watsonx, modelos abertos) · RAG · agentes · LangChain · OCR · Langfuse
- **Front-end:** TypeScript · React · Node
- **Infra:** Docker · Kubernetes (IBM Cloud) · ArgoCD · GitHub Actions · Keycloak · ClamAV
- **Dados:** análise de dados · machine learning · H2O.ai · geoprocessamento

## Projetos públicos

| Projeto | O quê |
|---|---|
| [tavily-lgpd-benchmark](https://github.com/maellson/tavily-lgpd-benchmark) | 100 buscas sobre LGPD por um gateway de busca: o que funciona e quanto consome |
| [AssistenteContexto](https://github.com/maellson/AssistenteContexto) | assistente que lê documentos anexos e responde, resume e extrai informação |
| [limpeza_dados_privacidade_ml](https://github.com/maellson/limpeza_dados_privacidade_ml) | limpeza de dados com foco em privacidade para machine learning |
| [lgpdnowgpt](https://github.com/maellson/lgpdnowgpt) | especialistas de IA por área de conhecimento para a equipe LGPDNOW |
| [Curso_H2o](https://github.com/maellson/Curso_H2o) | exemplos do curso de IA com H2O.ai ministrado em universidades |

## Contato

Abra uma issue num dos projetos ou fale comigo pelo site.
