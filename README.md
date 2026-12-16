# Geilson Ferreira

### Engenharia de Dados | Python · SQL · Databricks | Jornalismo & História

Construo pipelines de dados públicos de ponta a ponta — da coleta via API à camada analítica pronta para BI — unindo 15 anos de apuração jornalística em TV ao rigor de quem confere a fonte antes de confiar no número.

## Projeto em destaque

### Pipeline da bancada capixaba na Câmara dos Deputados
Pipeline end-to-end no **Databricks** (arquitetura medalhão, Unity Catalog, Delta Lake) que coleta na API de Dados Abertos da Câmara os gastos da cota parlamentar dos deputados federais do Espírito Santo (2023–2026), normaliza e consolida em camada Gold pronta para dashboard. Job agendado com 5 tasks, sem intervenção manual.
- Auditoria de dados: identificou lacuna de **R$ 5,97 milhões** entre (bruto − glosas) e o líquido efetivo, explicada por estornos/lançamentos compensatórios — com tratamento contábil documentado na camada Gold.
- Decisões de engenharia registradas: paginação resiliente de API, saneamento de sinal do `valor_liquido`, deduplicação por chave composta para não apagar estornos legítimos.
- Stack: Python · PySpark · Spark SQL · Databricks Jobs · Delta Lake

## Outros projetos
- **Conversão de formato para TV** — automação Python (MoviePy/FFmpeg) que converte mídia vertical 9:16 para 16:9 com fundo preenchido, no padrão de transmissão.
- **Automação de dados de audiência de TV** — tratamento e organização de audiência por faixa horária, conteúdo e editoria para decisão editorial.
- Em andamento: Censo Imperial de 1872 (ES) e monitor de editais da SEDU/ES.

## Stack
- **Engenharia de dados:** Databricks, PySpark, Delta Lake, arquitetura medalhão, orquestração de jobs, SQL
- **Python:** Pandas, Requests, BeautifulSoup, automações com logging e tratamento de erros
- **Dados e BI:** Supabase/PostgreSQL, SQLite, Power BI, Excel
- **Mídia:** FFmpeg, MoviePy, Playwright

## Formação
- Ciência da Computação (em andamento)
- Bacharelado em Comunicação Social – Jornalismo
- Licenciatura em História · Especialização em História do Brasil

A base em jornalismo e história é o diferencial: crítica de fontes, contextualização de números e leitura de regras de negócio antes do código.
