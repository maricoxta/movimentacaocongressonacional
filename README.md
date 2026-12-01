# Agenda do Congresso para o municipalismo

ETL que extrai a agenda da **Câmara dos Deputados** e do **Senado Federal**, classifica cada evento numa das **18 áreas técnicas** do municipalismo e serve os próximos 7 dias num dashboard. Foi feito para o acompanhamento legislativo da CNM (Confederação Nacional de Municípios).

> 📌 **Este foi meu primeiro pipeline de dados.** Ele evoluiu para o [legislativo-dashboard](https://github.com/maricoxta/legislativo-dashboard), que troca a classificação por palavras-chave por um modelo de ML avaliado, o SQLite local pelo Postgres na nuvem e o agendador local pelo GitHub Actions. A seção [O que eu faria diferente](#o-que-eu-faria-diferente) resume a evolução.

## Arquitetura

```mermaid
flowchart LR
  C[API Câmara<br/>comissões e plenário] --> E
  S[API Senado<br/>comissões e agenda] --> E
  E[Extratores Python<br/>etl/extractor_*.py] --> K[Categorizador<br/>palavras-chave + score]
  K --> DB[(SQLite)]
  SCH[schedule<br/>ETL a cada 1h<br/>situação a cada 30 min] -.-> E
  DB --> API[Flask REST API]
  API --> W[Dashboard<br/>HTML + CSS + JS]
```

| Camada | Arquivos |
|---|---|
| Extração | `etl/extractor_camara.py`, `etl/extractor_senado.py` |
| Categorização | `etl/categorizador.py` (score por palavra-chave, limiar mínimo de 0.1) |
| Carga e logs | `etl/database_manager.py`, tabela `logs_atualizacao` |
| Orquestração | `etl/etl_main.py` (biblioteca `schedule`) |
| API | `api/app.py` (Flask) |
| Front-end | `web/` |

## Modelo de dados

| Tabela | Conteúdo |
|---|---|
| `eventos` | um evento da agenda, com fonte (`camara`/`senado`), situação e área técnica atribuída |
| `areas_tecnicas` | as 18 áreas e as palavras-chave de cada uma |
| `estatisticas_projetos` | aprovação e reprovação de projetos por área |
| `logs_atualizacao` | uma linha por execução: status, eventos novos e atualizados |

As 18 áreas: Assistência Social, Consórcios Públicos, Contabilidade Pública, Cultura, Defesa Civil, Desenvolvimento Rural, Educação, Finanças, Jurídico, Meio Ambiente e Saneamento, Mulheres, Obras e Transferências, Orçamento Público, Planejamento Territorial e Habitação, Previdência, Saúde, Transporte e Mobilidade, Turismo.

## Como rodar

```bash
pip install -r requirements.txt
python populate_sample.py        # opcional: dados de exemplo
python etl/etl_main.py uma-vez   # ou: python etl/etl_main.py agendar
python api/app.py                # API em http://localhost:5000
```

Depois abra `web/index.html` (ou rode `python -m http.server 8000` dentro de `web/`). Há um guia passo a passo em [QUICKSTART.md](QUICKSTART.md).

Endpoints úteis: `GET /api/health`, `GET /api/eventos`, `GET /api/areas/contadores`, `GET /api/logs`.

## O que eu faria diferente

Olhando hoje, com mais experiência em engenharia de dados:

| Aqui | Problema | No legislativo-dashboard |
|---|---|---|
| Palavras-chave com limiar manual | Não tem como medir se a classificação está certa | TF-IDF + Regressão Logística com divisão temporal e F1 gravado a cada execução |
| SQLite + `schedule` num processo local | Para quando o computador desliga; não tem histórico de execução | GitHub Actions com cron e Postgres gerenciado |
| Muitos scripts soltos (`clear_db.py`, `check_data.py`, `atualização_json.py`…) | Não fica claro qual é o caminho oficial | Um job por tabela, idempotente (upsert) |
| Datas gravadas como texto (`"23/07/2025 às 15:45"`) | Não dá para ordenar nem filtrar por período no banco | `timestamptz` |
| Sem testes automatizados | Uma mudança na API quebra em silêncio | Contrato de colunas: o job falha se o layout mudar |
