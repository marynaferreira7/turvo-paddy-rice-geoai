# 🛡️ Auditoria Pública de QA/QC — 6 Portões Contratuais (`24/24 PASS`)

Este diretório disponibiliza, de forma **transparente e auditável**, os contratos de qualidade (*Contract-Driven Quality Gates*) e os relatórios sanitizados da auditoria executada sobre os artefatos finais do projeto **Mapeamento de Arroz Irrigado em Escala de Talhão (10 m) — Litoral Sul de Santa Catarina (Safra 2025/2026)**.

O objetivo desta camada pública é comprovar rigor geodésico, biofísico, estatístico (*anti-leakage*), cartográfico e de conformidade **LGPD/IP** **sem expor** o código-fonte proprietário (`src/`), pesos do modelo ou bases amostrais brutas.

## 📁 Conteúdo deste Diretório

| Arquivo | Finalidade |
| :--- | :--- |
| [`contracts_spec.yaml`](contracts_spec.yaml) | Especificação declarativa dos **6 Portões** e **24 verificações contratuais** (limiares, invariantes topológicas, regras *anti-leakage* e filtros LGPD/IP). |
| [`audit_report_6_gates.json`](audit_report_6_gates.json) | Relatório estruturado e sanitizado (`JSON`) com o resultado auditado de cada portão (`24/24 PASS`), métricas de paridade IBGE/PAM e validação espacial (`Spatial Block CV` + `LOMO-CV`). |
| [`audit_report_6_gates.md`](audit_report_6_gates.md) | Resumo executivo legível (`Markdown`) dos 6 Portões, reconciliação municipal e estudo de ablação multi-sensor. |

## 🔒 Política de Sanitização (LGPD & Propriedade Intelectual)

Todos os arquivos deste diretório foram sanitizados para publicação pública:
- **Zero PII / Dados Fundiários:** nenhum CPF, CNPJ, código CAR não mascarado ou coordenada de propriedade individual.
- **Zero Vazamento de Infraestrutura / IP:** nenhum caminho absoluto local, credencial, lista proprietária de atributos de engenharia ou peso de modelo.
- **Rastreabilidade Estatística Completa:** números 100% sincronizados com os artefatos auditados (`7` municípios, `50.715,8 ha` líquidos, `2.885` talhões, `0` sobreposições, `Macro-F1 LOMO-CV = 0,9903`, `24/24 PASS`).
