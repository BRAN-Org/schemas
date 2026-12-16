# Schemas Oficiais de Dados — BRAN Org (`BRAN-Org/schemas`)

Este repositório centraliza os **JSON Schemas oficiais (`v1`)** e o modelo matemático do **Índice de Confiabilidade BRAN (`0–100`)** usados em todas as bases de dados abertas da organização.

---

## Princípios de Integridade

1. **Fidelidade à fonte:** Os dados reproduzem exatamente a publicação original, com hash criptográfico SHA-256. Campos ausentes na origem permanecem `null` ou `N/A` (nunca são inventados).
2. **Rastreabilidade completa:** Todo registro possui identificador único (`id` canônico, `doi`, `OJS ID` ou `Handle`) e manifesto `provenance.json`.
3. **Transparência de lacunas:** Edições históricas não digitalizadas na fonte original são documentadas explicitamente no mapa temporal e refletidas na pontuação de confiabilidade.

---

## Schemas Disponíveis

| Schema | Versão | Arquivo | Finalidade |
| :--- | :---: | :--- | :--- |
| **Artigos & Anais** | `v1` | [`schemas/article.v1.schema.json`](schemas/article.v1.schema.json) | Contrato de metadados de artigos, trabalhos, autoria, proveniência e validação. |
| **Eventos Acadêmicos** | `v1` | [`schemas/event.v1.schema.json`](schemas/event.v1.schema.json) | Estrutura de conferências, edições, simpósios e periódicos. |
| **Proveniência & Score** | `v1` | [`schemas/provenance.v1.schema.json`](schemas/provenance.v1.schema.json) | Manifesto da base (`source_url`, `raw_data_sha256`, `temporal_coverage`, `trust_score`, `score_history`). |

---

## Índice de Confiabilidade BRAN (`0–100`)

Cada base de dados recebe uma nota determinística de **0 a 100 pontos** calculada automaticamente pela CRONA a partir de 5 dimensões auditáveis:

| Dimensão | Peso Máximo | Critério Objetivo |
| :--- | :---: | :--- |
| **1. Conformidade de Schema** | `25 pts` | `25` se 100% dos registros passam no `article.v1.schema.json`; `0` se houver erro estrutural. |
| **2. Cobertura Histórica** | `30 pts` | `(edições_catalogadas / total_edições_históricas) × 30` conforme `temporal_coverage`. |
| **3. Rastreabilidade (IDs)** | `20 pts` | `taxa_identificação_global × 20` (ausência de registros órfãos sem ID/DOI). |
| **4. Completude na Origem** | `15 pts` | `7.5 × taxa(título + autores + ano) + 7.5 × taxa(resumos)`. |
| **5. Preservação & Reprodutibilidade** | `10 pts` | `5 pts` por checksum SHA-256 íntegro + `5 pts` por DOI no Zenodo (bônus opcional, sem bloqueio de release). |

### Tetos Automáticos e Zonas de Cor

Para evitar notas artificialmente altas em acervos com lacunas severas ou ainda em saneamento, aplicam-se tetos objetivos:

- **Erro de schema:** teto automático em `39` pontos (`RED`).
- **Cobertura histórica inferior a 60% das edições (`coverage_ratio < 0.60`):** teto automático em `39` pontos (`RED`).
- **Estágio em saneamento manual (`curation_stage = "IN_CURATION"`):** teto automático em `69` pontos (`ORANGE`).
- **Cobertura histórica parcial (`0.60 <= coverage_ratio < 0.95`):** teto automático em `84` pontos (`YELLOW`).

| Faixa de Nota | Zona | Significado |
| :---: | :---: | :--- |
| **85 – 100** | 🟢 **Verde** | **Auditado e Completo** — Cobertura integral, schema válido, rastreabilidade e preservação verificadas. |
| **70 – 84** | 🟡 **Amarela** | **Fiel à Fonte (Cobertura Parcial)** — Dados íntegros, porém com lacunas históricas documentadas na fonte original. |
| **40 – 69** | 🟠 **Laranja** | **Em Averiguação** — Base em processo ativo de saneamento, conferência de autoria ou revisão de metadados. |
| **0 – 39** | 🔴 **Vermelha** | **Acervo Fragmentado / Crítico** — Grandes lacunas históricas de edições ou base ainda não auditada. |

---

## Validação Local

```bash
python3 scripts/validate_data.py --dir /caminho/para/base-open-database
```
