# Schemas de Dados — BRAN Org (`BRAN-Org/schemas`)

Este repositório reúne os JSON Schemas (`v1`) e o critério de cálculo do **Índice de Maturidade (`0–100`)** aplicados às bases bibliométricas da organização.

---

## Princípios

1. **Fidelidade à origem:** Os registros reproduzem o que foi publicado na fonte original. Campos ausentes na publicação permanecem `null` ou `N/A`.
2. **Rastreabilidade:** Todo registro possui identificador único (`id`, `doi`, `OJS ID` ou `Handle`) e manifesto `provenance.json` com hashes SHA-256.
3. **Paridade entre formatos:** As versões `.json`, `.csv` e `.sqlite` (com FTS5) devem conter exatamente a mesma contagem de registros.

---

## Schemas

| Schema | Versão | Arquivo | Descrição |
| :--- | :---: | :--- | :--- |
| **Artigos e Anais** | `v1` | [`schemas/article.v1.schema.json`](schemas/article.v1.schema.json) | Estrutura de artigos, autoria, identificadores, proveniência e validação. |
| **Eventos** | `v1` | [`schemas/event.v1.schema.json`](schemas/event.v1.schema.json) | Metadados de conferências, edições e periódicos. |
| **Proveniência e Maturidade** | `v1` | [`schemas/provenance.v1.schema.json`](schemas/provenance.v1.schema.json) | Manifesto da base (`source_url`, `raw_data_sha256`, `temporal_coverage`, `quality_diagnostics`, `maturity_score`, `score_history`). |

---

## Índice de Maturidade (`0–100`)

Cada base recebe uma pontuação automática de `0` a `100` calculada pela CRONA a partir de cinco verificações objetivas:

| Dimensão | Peso | O que é auditado |
| :--- | :---: | :--- |
| **1. Schema e Unicidade** | `25 pts` | Conformidade com `article.v1.schema.json`, ausência de IDs duplicados e codificação UTF-8 íntegra. |
| **2. Paridade e Checksums** | `10 pts` | Mesma contagem de registros em `.json`, `.csv` e `.sqlite` + tabela FTS5 ativa (`6 pts`) e hash SHA-256 (`4 pts`). |
| **3. Rastreabilidade e Acesso** | `20 pts` | Registros com identificador (`10 pts`) e link ativo para PDF ou página original (`10 pts`). |
| **4. Campos Bibliográficos** | `15 pts` | Presença real de título (`5 pts`), autoria não vazia (`5 pts`) e ano válido (`5 pts`) — sem punir ausência de resumo em acervos antigos. |
| **5. Cobertura Histórica** | `30 pts` | Proporção de edições/anos catalogados frente ao total histórico existente (`temporal_coverage`). |

### Tetos e Zonas

- **Erro de schema, ID duplicado, divergência entre JSON/CSV/SQLite ou estágio `RAW`:** teto `49` (`RED`).
- **Saneamento manual em curso (`IN_CURATION`):** teto ajustado à faixa `ORANGE` (`<= 69`).
- **Cobertura histórica inferior a `60%`:** teto `68` (`ORANGE` — acervo fragmentado na origem).
- **Cobertura histórica parcial (`60%` a `94,9%`):** teto `85` (`YELLOW`).

| Faixa | Zona | Significado |
| :---: | :---: | :--- |
| **90 – 100** | 🟢 **Verde** | **Completo e Auditado** — Cobertura >= 95%, schema válido, paridade entre formatos e links preservados. |
| **70 – 89** | 🟡 **Amarelo** | **Validado (Cobertura Parcial)** — Dados auditados, com lacunas históricas documentadas na fonte. |
| **50 – 69** | 🟠 **Laranja** | **Em Curadoria / Fragmentado** — Base em revisão de metadados ou com mais de 40% das edições ausentes na origem. |
| **0 – 49** | 🔴 **Vermelho** | **Bruto / Erro Estrutural** — Falha de schema, IDs duplicados, dessincronia entre formatos ou base não auditada. |

---

## Validação Local

```bash
python3 scripts/validate_data.py --dir /caminho/para/base-open-database
```
