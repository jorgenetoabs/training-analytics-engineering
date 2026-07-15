## Contexto do Projeto

No mercado financeiro, dados não são apenas registros em um banco de dados; eles representam o patrimônio, a privacidade e a confiança dos clientes. À medida que as instituições migram para arquiteturas de dados modernas e descentralizadas, como o dbt Mesh, o desafio deixa de ser apenas mover o dado e passa a ser o controle federado sobre ele.

Um pipeline de dados sem governança gera relatórios não confiáveis, enquanto um pipeline sem cibersegurança expõe informações sensíveis (PII) a vazamentos. No cenário brasileiro, o Banco Central do Brasil (BACEN) impõe regras rígidas de segurança cibernética e rastreabilidade através da Resolução CMN 4.893. Por isso, o papel do Analytics Engineer vai além da escrita de códigos SQL e Python eficientes: ele precisa garantir que o dado seja limpo, auditável, seguro e que sua origem e transformações sejam perfeitamente mapeadas por meio de linhagem de dados.

## Objetivos do Projeto

- **Compreender e operacionalizar a linhagem de dados** para rastrear o fluxo das informações desde a origem até o consumo final, permitindo a identificação de causas raiz e a auditoria granular de todas as transformações ocorridas no pipeline.
- **Conectar as exigências regulatórias do Banco Central do Brasil** (Resolução CMN 4.893 e a nova CMN 5.274/2025) e as diretrizes da FEBRABAN 2026 à engenharia de analytics, convertendo obrigações de conformidade em requisitos técnicos de arquitetura segura.
- **Dominar padrões de governança federada e moderna** por meio da implementação de dbt Mesh, utilizando contratos de dados (Data Contracts) para garantir estabilidade, escalabilidade e a autonomia necessária para domínios financeiros complexos.
- **Garantir a resiliência e a cibersegurança nos pipelines**, identificando vulnerabilidades e aplicando controles de acesso baseados em privilégio mínimo, técnicas de mascaramento de dados sensíveis e harmonização com a LGPD e o Sigilo Bancário.
- **Aplicar o framework internacional de qualidade DAMA-DMBOK2** sob a ótica de Site Reliability Engineering (SRE), estabelecendo SLAs analíticos e SLOs de dados que assegurem a confiabilidade e a utilidade da informação como um produto de negócio.

## Curadoria de Fontes

Este projeto consolidou uma base de conhecimento fundamentada em 48 fontes de alta autoridade técnica e regulatória. Abaixo, são disponibilizados os links originais para as 5 referências fundamentais que serviram de pilar para este estudo:

1. **Banco Central do Brasil: Resolução CMN nº 4.893/2021**
   Link: [https://www.bcb.gov.br/content/about/legislation_norms_docs/CMN_Resolution_No_4,893_2021.pdf](https://www.bcb.gov.br/content/about/legislation_norms_docs/CMN_Resolution_No_4,893_2021.pdf)  
   Diretrizes mandatórias para segurança cibernética e contratação de serviços em nuvem no âmbito do SFN.

3. **IBM: Fundamentação Teórica sobre Linhagem de Dados (Data Lineage)**
   Link: [https://www.ibm.com/br-pt/think/topics/data-lineage](https://www.ibm.com/br-pt/think/topics/data-lineage)  
   Base conceitual para rastreamento do fluxo de informações e visibilidade sobre transformações em processos de dados.

4. **Portal Gov.br: Guia da Lei Geral de Proteção de Dados (LGPD)**
   Link: [https://www.gov.br/mds/pt-br/acesso-a-informacao/governanca/integridade/campanhas/lgpd](https://www.gov.br/mds/pt-br/acesso-a-informacao/governanca/integridade/campanhas/lgpd)  
   Documentação oficial sobre os direitos fundamentais de liberdade, privacidade e o tratamento de dados pessoais no Brasil.

5. **dbt Labs: Melhores Práticas de Governança de Dados**
   Link: [https://www.getdbt.com/blog/data-governance-best-practices/](https://www.getdbt.com/blog/data-governance-best-practices/)  
   Arcabouço técnico para implementação de governança moderna em pipelines de analytics engineering.

6. **ANPD: Guia Orientativo sobre Agentes de Tratamento e Encarregado**
   Link: [https://www.gov.br/anpd/pt-br/assuntos/noticias/inclusao-de-arquivos-para-link-nas-noticias/2021-05-27-guia-agentes-de-tratamento_final.pdf](https://www.gov.br/anpd/pt-br/assuntos/noticias/inclusao-de-arquivos-para-link-nas-noticias/2021-05-27-guia-agentes-de-tratamento_final.pdf)  
   Orientações da Autoridade Nacional de Proteção de Dados sobre as responsabilidades dos controladores e operadores.
